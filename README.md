# 🔐 GitForesight

**Transformando o histórico do seu projeto em uma visão dos riscos que podem surgir amanhã.**

O GitForesight é uma plataforma de análise de repositórios GitHub desenvolvida para identificar padrões de desenvolvimento e auxiliar na identificação de riscos técnicos e organizacionais em projetos de software.

A ferramenta utiliza informações do histórico do repositório para calcular indicadores, identificar áreas críticas e apresentar análises que apoiam a tomada de decisão pelas equipes de desenvolvimento.

Em vez de observar apenas o que aconteceu, o GitForesight busca ajudar as equipes a compreender possíveis consequências dos padrões identificados no projeto.

---

## 💡 A ideia

Projetos de software acumulam informações valiosas em seu histórico: quem altera determinados arquivos, quais módulos sofrem mais mudanças, onde ocorre mais retrabalho e como a colaboração se distribui ao longo do tempo.

O GitForesight utiliza essas informações para identificar padrões e transformar dados históricos em indicadores de risco.

A proposta é responder perguntas como:

- Quais partes do projeto apresentam maior concentração de alterações?
- Quais arquivos podem representar pontos críticos de manutenção?
- Existe concentração de conhecimento em poucos desenvolvedores?
- Quais áreas merecem maior atenção da equipe?

## 🔮 Análise e simulação de riscos

Um dos objetivos do GitForesight é permitir a avaliação de cenários hipotéticos a partir dos dados históricos do repositório.

Por exemplo, imagine que determinado desenvolvedor seja responsável por grande parte das alterações em um módulo importante.

Uma simulação de saída desse desenvolvedor pode ajudar a identificar:

- Arquivos potencialmente afetados;
- Módulos com concentração de conhecimento;
- Arquivos sem um segundo mantenedor identificado;
- Nível estimado de risco.

As simulações não representam previsões determinísticas. Elas utilizam os padrões observados no histórico para estimar possíveis impactos.

## 📊 Indicadores analisados

O GitForesight utiliza informações do histórico do repositório para construir indicadores, incluindo:

- Frequência e distribuição de commits;
- Participação dos desenvolvedores;
- Arquivos mais alterados;
- Churn de código;
- Concentração de conhecimento;
- Identificação de hotspots;
- Histórico de alterações;
- Classificação de riscos.

Os indicadores são apresentados por meio de visualizações e informações organizadas no dashboard.

## 🎯 Problema

Métricas tradicionais de Git mostram principalmente o que aconteceu.

Por exemplo:

- Quantidade de commits;
- Número de contribuidores;
- Arquivos mais alterados.

Essas informações são úteis, mas não respondem sozinhas a perguntas importantes:

- O que acontece se um desenvolvedor deixar o projeto?
- Qual módulo apresenta maior concentração de conhecimento?
- Onde devemos concentrar nossos esforços de manutenção?
- Quais áreas podem representar riscos para a continuidade do desenvolvimento?

O GitForesight busca transformar dados históricos em informações que auxiliem essas decisões.

## 🚀 Proposta de valor

O GitForesight transforma o histórico de desenvolvimento em uma ferramenta de análise de riscos.

A plataforma busca ir além da pergunta:

**"O que aconteceu?"**

E oferecer informações para refletir sobre:

**"Quais riscos podem surgir se os padrões atuais continuarem?"**

## 🏗️ Arquitetura e funcionamento

De forma simplificada, o fluxo da plataforma envolve:

1. Conexão com o GitHub;
2. Seleção do repositório e da branch;
3. Coleta e processamento dos dados;
4. Cálculo dos indicadores;
5. Identificação e classificação de riscos;
6. Apresentação dos resultados no dashboard;
7. Geração de relatórios e análises.

### Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem principal |
| Streamlit | Interface e dashboard |
| FastAPI | API e serviços de backend |
| SQLite | Persistência de dados |
| Git e GitHub | Controle de versão e integração com repositórios |
| Pandas | Tratamento e análise de dados |
| Plotly / Altair | Visualizações e gráficos |
| Docker | Empacotamento e execução da aplicação |
| Stripe | Integração com pagamentos e planos |

## ⚙️ Instalação e execução

O projeto pode ser executado utilizando Docker e Docker Compose.

### Pré-requisitos

- Docker Desktop instalado;
- Docker Compose disponível;
- Acesso à configuração da aplicação GitHub;
- Arquivos de configuração e credenciais necessários para as integrações utilizadas.

### Configuração

Antes de iniciar a aplicação, configure os arquivos de credenciais e integração necessários:

- `.streamlit/secrets.toml`;
- `secrets/github-private-key.pem`.

A chave privada deve corresponder à aplicação GitHub configurada para o projeto. As demais configurações devem seguir os parâmetros utilizados pelo ambiente de execução.

**Importante:** não publique credenciais, tokens ou chaves privadas em repositórios públicos.

### Executando com Docker

Na pasta raiz do projeto, execute:

```bash
docker compose pull
```

Em seguida:

```bash
docker compose up -d
```

Após a inicialização, os serviços estarão disponíveis em:

- **Dashboard:** http://localhost:8501
- **API:** http://localhost:8000

Para encerrar os serviços:

```bash
docker compose down
```

## 📈 Funcionalidades desenvolvidas

O GitForesight reúne funcionalidades voltadas à análise e ao gerenciamento de riscos em repositórios:

- Autenticação e integração com GitHub;
- Conexão e seleção de repositórios;
- Seleção de branch para análise;
- Processamento do histórico de desenvolvimento;
- Cálculo e classificação de indicadores de risco;
- Identificação de hotspots;
- Visualização de informações no dashboard;
- Análise preditiva e simulação de cenários;
- Histórico de análises;
- Exportação de relatórios em PDF;
- Configurações de análise por repositório;
- Gerenciamento de planos e permissões;
- Gerenciamento de equipes e acesso de visualizadores a repositórios autorizados.

## 🎓 Projeto acadêmico

O GitForesight foi desenvolvido como projeto acadêmico, com o objetivo de aplicar conhecimentos de:

- Engenharia de Software;
- Desenvolvimento de Sistemas;
- Análise de Dados;
- Gerenciamento de Projetos;
- Git e GitHub;
- DevOps;
- Segurança da Informação;
- Análise de Riscos.

## 🎥 Demonstração

**Vídeo de apresentação e demonstração do GitForesight:**

[[INSERIR LINK DO VÍDEO NO YOUTUBE](https://youtu.be/V3UD5bV7Usw?si=2D0PxsoEd9JIpWut)]

## Prints

### Banner de Apresentação
![Banner](docs/images/banner.png)

### Dashboard principal
![Dashboard](docs/images/dashboard.png)

### Hotspots
![Hotspots](docs/images/hotspots.png)

### Simulação de Turnover
![Turnover](docs/images/turnover-simulation.png)

## 👥 Integrantes

| Nome completo | Matrícula | Turma |
|---|---|---|
| [Nome completo] | [Matrícula] | [Turma] |
| Maria Clara Guerreira Moita Viana | UC23102254 |
| Maria Fernanda Lopes Rodrigues de Sousa | UC23101646 |

## ⚠️ Sobre as análises

As análises e simulações produzidas pelo GitForesight são estimativas baseadas nos dados disponíveis e nos padrões identificados no histórico do repositório.

Os resultados devem ser utilizados como apoio à tomada de decisão, não como garantia de acontecimentos futuros.

---

**GitForesight — Transformando histórico em visão de risco.**
