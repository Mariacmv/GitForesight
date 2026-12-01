# GitForesight — Política de Privacidade e Diretrizes Legais (LGPD)

**Última atualização:** dezembro de 2026
**Versão:** 2.0

---

## 1. Visão geral e propósito

O **GitForesight** é uma ferramenta analítica que transforma o histórico de repositórios Git em indicadores de risco técnico e organizacional: concentração de conhecimento, hotspots de código, tendência de risco e simulação do impacto da saída de pessoas.

Este documento descreve quais dados pessoais o GitForesight trata, como os protege e quais pontos ainda estão em desenvolvimento, em relação à **Lei Geral de Proteção de Dados (LGPD — Lei nº 13.709/2018)**. Ele acompanha o documento de Análise Legal e de Privacidade (v3.0) do projeto.

---

## 2. Categorias de dados tratados

### 2.1 Dados de autores de commits (repositório analisado)

Gravados em arquivos CSV na pasta `data/` do servidor onde o app executa:

- nome e e-mail do autor do commit;
- data e hora das alterações;
- **mensagem do commit** (exibida, por exemplo, nos alertas da Visão Geral);
- hash do commit, caminho dos arquivos alterados e quantidade de linhas adicionadas e removidas.

O GitForesight **não armazena o conteúdo dos arquivos nem trechos de código ou de diffs**. O repositório é clonado em uma pasta temporária durante a análise e essa pasta é apagada ao final.

### 2.2 Indicadores derivados

- participação de cada pessoa nas alterações de cada arquivo (concentração de conhecimento);
- score de risco semanal e ranking de hotspots;
- resultados de simulação de saída de uma pessoa.

### 2.3 Dados dos usuários da aplicação

Gravados em um banco SQLite local: nome, e-mail, hash da senha (PBKDF2-HMAC-SHA256 com salt), hashes de tokens de sessão e de recuperação de senha, identificador e login da conta GitHub, instalações do GitHub App e o token de acesso do GitHub, **criptografado** (Fernet).

### 2.4 Dados sensíveis

O sistema não coleta dados pessoais sensíveis (origem racial, convicção religiosa, opinião política, saúde ou biometria). Trata apenas metadados profissionais de engenharia de software.

---

## 3. Bases legais (Art. 7º da LGPD)

- **Legítimo interesse (Art. 7º, IX):** avaliação preventiva da saúde técnica do software, mitigação de riscos operacionais e continuidade do negócio da organização responsável pelo projeto. Exige equilíbrio entre essa finalidade e os direitos dos titulares, com transparência.
- **Execução de contrato ou procedimentos preliminares (Art. 7º, V):** gestão e acompanhamento de entregas no âmbito de relações de trabalho ou prestação de serviços. Para os dados de cadastro de quem usa o GitForesight, a base é a prestação do próprio serviço.

---

## 4. Privacidade desde a concepção: situação atual

### 4.1 Controles implementados

- **Minimização:** o sistema grava apenas metadados do histórico; o conteúdo dos arquivos não é armazenado e o clone temporário é apagado ao final da análise.
- **Acesso limitado:** o acesso aos repositórios é feito por GitHub App, restrito aos repositórios que o usuário autorizar. O sistema só clona e consulta; não realiza push, merge nem qualquer alteração no repositório. As permissões do GitHub App devem ser configuradas como somente leitura no painel do GitHub.
- **Credenciais:** token do GitHub criptografado em repouso; senhas com PBKDF2-HMAC-SHA256 e salt; tokens de sessão e de recuperação guardados apenas como hash.
- **Autenticação segura:** OAuth 2.0 com PKCE e `state`; as comunicações com o GitHub usam HTTPS.
- **Erros sem vazamento:** mensagens de erro do clone não repassam o texto original, que poderia conter o token.
- **Arquivos locais fora do Git:** banco de dados e dados de análise não são versionados.

### 4.2 Retenção

O GitForesight **não é stateless**. Mantém o banco local (usuários, contas e tokens criptografados) e os CSVs da última análise, que são sobrescritos a cada nova análise. Ainda não há rotina automática de exclusão nem prazo de retenção definido.

### 4.3 Em desenvolvimento

- **Pseudonimização** de nomes e e-mails de autores em telas e exportações (previsto, ainda não implementado).
- Aviso de privacidade dentro da interface, descrevendo finalidade e tratamento.
- Política de retenção e exclusão de CSVs e de contas.
- Exportação de relatórios com opção de pseudonimização.

---

## 5. Uso adequado e restrições (anti-vigilância)

O GitForesight foi concebido para **análise de risco técnico e saúde arquitetural do software**.

- **Proibição de vigilância individual:** é expressamente desencorajado usar as métricas para ranqueamento punitivo, vigilância abusiva ou avaliação de desempenho individual sem contexto.
- **Foco organizacional:** a concentração de conhecimento serve para identificar necessidade de pair programming, revisão cruzada, documentação ou redistribuição de tarefas, não para responsabilizar pessoas.
- **Simulações são hipóteses:** tendência e cenários de saída são estimativas de apoio à decisão, não previsões garantidas.
- **Compartilhamento seguro:** ao apresentar resultados fora da equipe, prefira repositórios próprios ou, quando disponível, ative a pseudonimização.

---

## 6. Direitos dos titulares (Art. 18 da LGPD)

Os colaboradores cujo nome ou e-mail aparece no histórico dos repositórios analisados podem:

1. **Confirmação e acesso:** saber se seus metadados de commits são analisados e conhecer os critérios de cálculo (descritos neste documento e na documentação do projeto).
2. **Anonimização em relatórios:** solicitar à organização administradora que seus dados identificáveis sejam mascarados em visualizações e relatórios. Até a pseudonimização estar implementada na aplicação, o atendimento é feito pela organização que administra o uso da ferramenta.
3. **Exclusão de credenciais:** solicitar a remoção das credenciais e tokens associados à sua conta ao descontinuar o uso. Hoje o pedido é tratado pela equipe responsável pela instância; a exclusão automática pela própria aplicação é um próximo passo.

---

## 7. Responsabilidade sobre repositórios de terceiros

O GitForesight opera sobre os repositórios expressamente autorizados pelo usuário ou pela organização contratante. Cabe à entidade controladora que autorizou o acesso garantir que a análise respeite suas políticas internas de privacidade e os contratos de trabalho.
