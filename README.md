# 🔐 GitForesight

> **Transformando o histórico do seu projeto em uma visão dos riscos que podem surgir amanhã.**

O **GitForesight** analisa o histórico de repositórios Git do GitHub para identificar riscos técnicos e organizacionais: conhecimento concentrado em poucas pessoas, arquivos que mudam demais e o impacto potencial da saída de um desenvolvedor.

Em vez de só mostrar o que já aconteceu, ele usa o histórico para **simular cenários e estimar seus possíveis impactos**.

## 💡 A ideia

Métricas tradicionais de Git dizem o que aconteceu: quantos commits, quem contribuiu, qual arquivo mudou mais. Elas não respondem às perguntas que importam para uma equipe:

> O que acontece se esse desenvolvedor sair?
>
> Qual módulo representa maior risco para o projeto?
>
> Onde devemos concentrar nosso esforço de manutenção?

O GitForesight transforma o histórico em informação para decisão:

```text
Repositório Git → Coleta → Métricas por semana → Risco e hotspots → Simulação → Dashboard
```

## ✅ O que já funciona

- **Login** com e-mail e senha (recuperação de senha e "manter sessão") e **login com GitHub** (OAuth 2.0 com PKCE).
- **GitHub App:** o usuário escolhe quais repositórios o GitForesight pode ler.
- **Escolha de conta, repositório e branch**, com busca.
- **Primeira análise** em 6 etapas, com progresso e achados parciais: clonar, indexar commits, gerar a base de dados, mapear contribuidores, calcular o risco por semana e identificar hotspots.
- **Score de risco semanal (0 a 100)**, classificado em baixo, moderado, alto e crítico.
- **Hotspots:** arquivos com muita frequência de alteração, alto churn e arquivos sensíveis (como `.env`, `auth`, `config`).
- **Concentração de conhecimento:** um arquivo fica "sem segundo mantenedor" quando uma pessoa concentra 80% ou mais das alterações.
- **Simulação de saída de desenvolvedor** (módulo `backend/app/simulation.py`).
- **Visão Geral** no dashboard: 4 indicadores, heatmap de risco por semana, tendência do score com projeção linear de 4 semanas e alertas por commit.

### Exemplo de simulação

```text
CENÁRIO: saída de uma pessoa

Participação no código:             92,9%
Arquivos afetados:                  32
Arquivos sem segundo mantenedor:    28
Arquivos de segurança órfãos:       1
Módulos críticos:                   4
Principal área afetada:             cashclash

Risco estimado: CRÍTICO
```

Exemplo gerado com os dados de teste da pasta `data/`.

A ferramenta não afirma que o evento vai acontecer. Ela usa os padrões do histórico para **estimar o impacto potencial** de cada cenário.

## 🏗️ Como funciona

| Etapa | O que faz |
|---|---|
| 1. Coleta | Clona a branch escolhida em uma pasta temporária (GitPython) e lê o histórico. A API do GitHub lista contas, repositórios e branches. |
| 2. Base de dados | Gera `commits.csv` e `file_changes.csv` (pasta `data/`). |
| 3. Métricas | Agrega por semana commits, contribuidores, arquivos e linhas alteradas (`analysis.csv`). |
| 4. Risco | Calcula o score semanal (`risk.csv`). |
| 5. Hotspots e concentração | Ranking de arquivos críticos e donos de conhecimento. |
| 6. Dashboard | Interface em Streamlit. |

O clone temporário é apagado ao final da análise.

### Como o score é calculado

Cada indicador semanal é dividido por um valor de referência e limitado a 1. Os pesos são: linhas alteradas (35%), arquivos por commit (25%) e alterações em arquivos sensíveis (40%). O resultado vai de 0 a 100: **crítico** a partir de 70, **alto** a partir de 40, **moderado** a partir de 20.

Os valores de referência são iniciais e precisam ser calibrados com mais repositórios.

## 🛠️ Tecnologias

- Python, Streamlit, pandas e NumPy
- GitPython e API REST do GitHub
- OAuth 2.0 com PKCE e GitHub App
- SQLite (usuários, contas e instalações) e arquivos CSV (resultados da análise)
- `cryptography` (Fernet) para o token do GitHub; `hashlib` (PBKDF2) para senhas
- Matplotlib

## ▶️ Como executar

Requer Python 3.11 ou superior.

```bash
git clone https://github.com/Mariacmv/GitForesight.git
cd GitForesight
python -m venv .venv
source .venv/bin/activate        # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Crie o arquivo `.streamlit/secrets.toml` com as credenciais do seu GitHub App (**nunca** envie esse arquivo ao repositório):

```toml
GITHUB_APP_ID = "..."
GITHUB_CLIENT_ID = "..."
GITHUB_CLIENT_SECRET = "..."
GITHUB_INSTALL_URL = "..."
GITHUB_PRIVATE_KEY_PATH = "caminho/para/a-chave-privada.pem"
GITHUB_REDIRECT_URI = "http://localhost:8501"
GITHUB_TOKEN_ENCRYPTION_KEY = "..."
```

Para gerar a chave de criptografia:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Inicie o dashboard:

```bash
streamlit run frontend/dashboard/app.py
```

## 🗂️ Estrutura

```text
backend/app        coleta, dataset, análise semanal, risco, hotspots, simulação, pipeline
backend/services   OAuth, GitHub App e armazenamento do token
backend/database   banco SQLite local
frontend/dashboard telas, componentes e estilos
data/              CSVs gerados pela análise
docs/              documentação do projeto
```

## 🔭 Roadmap

- [x] Coleta de dados do repositório
- [x] Análise de commits
- [x] Cálculo de churn
- [x] Identificação de hotspots
- [x] Análise de concentração de conhecimento
- [x] Sistema de classificação de risco
- [x] Simulação de saída de desenvolvedores
- [x] Dashboard: Visão Geral
- [ ] Telas de Heatmap de Risco e Análise Preditiva (simulador no dashboard)
- [ ] Comparação entre cenários na interface
- [ ] Pseudonimização de autores (LGPD)
- [ ] Exportação de relatórios (CSV e JSON)
- [ ] Histórico de análises anteriores
- [ ] Recomendações automáticas de mitigação
- [ ] Alertas por webhook e integração com CI/CD

## 📚 Documentação

A pasta `docs/` reúne o Documento de Visão, o Documento de Arquitetura, o Documento de Interface e Prototipação, a Especificação de Casos de Uso e a Análise Legal e de Privacidade. A política de privacidade está em [PRIVACY-LEGAL.md](PRIVACY-LEGAL.md).

## 🔒 Privacidade

O GitForesight trata nome, e-mail, data e mensagem dos commits, além do caminho dos arquivos e da quantidade de linhas alteradas. **Não armazena o conteúdo dos arquivos.** O token do GitHub é guardado criptografado. Detalhes, limites atuais e itens em desenvolvimento estão em [PRIVACY-LEGAL.md](PRIVACY-LEGAL.md).

## 🎓 Projeto acadêmico

Desenvolvido na Universidade Católica de Brasília (UCB), na disciplina de Soluções Computacionais do curso de Engenharia de Software, aplicando conceitos de Engenharia de Software, análise de dados, Git e GitHub, DevOps e análise de riscos.

## ⚠️ Sobre as previsões

As simulações **não são previsões determinísticas**. São estimativas baseadas nos padrões do histórico, para apoiar decisões, e não garantias de eventos futuros.

## 📄 Licença

Projeto acadêmico. A licença ainda não foi definida pela equipe.
