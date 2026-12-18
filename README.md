# 🛡️ DIO Agent — Cybersecurity & AppSec Edition - DESAFIO DIO - Rafael Henrique N Alves

> Especialização educacional do DIO Agent em Cibersegurança e Application Security, utilizando o Hermes Agent como ambiente de execução.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-AppSec-blue)
![Hermes](https://img.shields.io/badge/Hermes-Agent-orange)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6)
![Status](https://img.shields.io/badge/Status-Experimental-yellow)

## 📖 Sobre o projeto

Este projeto foi desenvolvido por **Rafael Henrique Nogueira Alves**, como parte de sua jornada de aprendizado em Inteligência Artificial, Cibersegurança e desenvolvimento de agentes especializados na DIO.

A proposta consiste em ampliar as competências do DIO Agent, preservando sua identidade original como mentor educacional e adicionando conhecimentos especializados em segurança da informação.

A especialização foi realizada por meio de:

- Engenharia de contexto.
- Personalização de instruções e comportamento.
- Desenvolvimento de skills especializadas.
- Construção de bases de conhecimento.
- Roteamento de múltiplas competências.
- Instruções de controle de qualidade.
- Integração nativa com Hermes Agent.
- Avaliação experimental de comportamento.

Não foi realizado fine-tuning do modelo de linguagem.

## 🎯 Objetivos

- Orientar estudantes na área de Cibersegurança.
- Ensinar conceitos de segurança de forma progressiva.
- Auxiliar na análise e compreensão de vulnerabilidades.
- Promover práticas de desenvolvimento seguro.
- Orientar a construção de projetos AppSec.
- Estimular a autonomia e o pensamento crítico.
- Incentivar práticas éticas e responsáveis de segurança.

## 🧠 Competências especializadas

| Área | Conhecimentos |
|---|---|
| Cibersegurança | Fundamentos, ameaças, riscos e controles |
| Segurança de redes | Protocolos, serviços, análise e proteção |
| Ethical Hacking | Metodologias e laboratórios autorizados |
| AppSec | Segurança de aplicações web e APIs |
| Desenvolvimento seguro | Python, Flask, SQLite e boas práticas |
| Análise de vulnerabilidades | Identificação, classificação e correção |
| Criptografia | Hashing, HMAC, autenticação e proteção de dados |
| DevSecOps | SAST, dependências, segredos e validação |
| Modelagem de ameaças | STRIDE e análise de riscos |
| Portfólio | Projetos educacionais e documentação técnica |

## 🏗️ Arquitetura

```mermaid
flowchart TD
    U[Estudante] --> H[Hermes Agent]
    H --> A[AGENTS.md]
    A --> P[Persona]
    A --> R[Roteamento de Skills]
    R --> SO[Skills Originais]
    R --> SE[Skills Especializadas]
    SO --> K[Base de Conhecimento]
    SE --> K
    K --> M[Modelo de Linguagem]
    M --> Q[Revisão de Qualidade Orientada por Instruções]
    Q --> F[Resposta ao Estudante]
```

A arquitetura representa conceitualmente a organização das instruções e competências do agente.

As etapas de roteamento e revisão são orientadas por instruções, não por um orquestrador determinístico desenvolvido neste projeto.

Saiba mais em [Arquitetura do agente](docs/architecture.md).

## 🧩 Skills desenvolvidas

### cybersecurity-learning

Skill destinada ao ensino e à orientação de estudantes em Cibersegurança.

Principais competências:

- Fundamentos de segurança.
- Linux e redes.
- Python aplicado à segurança.
- Ethical Hacking.
- Pentest autorizado.
- AppSec.
- Ferramentas de segurança.
- Planejamento de aprendizado.
- Construção de portfólio.

[Consultar skill](skills/cybersecurity-learning/SKILL.md)

### vulnerability-analysis

Skill destinada à análise técnica e educacional de vulnerabilidades.

Principais competências:

- Identificação de vulnerabilidades.
- Análise estática de código.
- Classificação de riscos.
- Identificação de causas raiz.
- Proposição de correções.
- Testes funcionais e de segurança.
- Testes de regressão.
- Documentação de limitações.

[Consultar skill](skills/vulnerability-analysis/SKILL.md)

## 📚 Base de conhecimento especializada

| Arquivo | Conteúdo |
|---|---|
| [cybersecurity-fundamentals.md](agent/knowledge/cybersecurity-fundamentals.md) | Fundamentos de segurança da informação |
| [web-security.md](agent/knowledge/web-security.md) | Segurança web, OWASP, APIs e desenvolvimento seguro |
| [network-security.md](agent/knowledge/network-security.md) | Redes, protocolos, ameaças e proteção |
| [security-tools.md](agent/knowledge/security-tools.md) | Ferramentas de análise e segurança |

Os arquivos funcionam como referências contextuais para as respostas do agente.

## ⚙️ Integração nativa com Hermes

Durante o desenvolvimento, foi identificada uma dificuldade no reconhecimento das skills personalizadas pelo mecanismo nativo do Hermes.

A investigação envolveu:

- Inspeção do código-fonte local do Hermes.
- Identificação dos mecanismos de descoberta de skills.
- Diagnóstico da raiz do projeto Git.
- Configuração de confiança do projeto.
- Criação de uma Junction no Windows.
- Correção dos metadados YAML.
- Testes de descoberta e carregamento.

As duas skills personalizadas foram reconhecidas e carregadas nativamente após os ajustes.

Nenhuma alteração no código-fonte do Hermes foi necessária.

[Consultar documentação da integração](docs/hermes-integration.md)

## 📊 Avaliação experimental

Foram realizadas duas fases de avaliação qualitativa.

| Competência | Avaliação inicial | Reteste |
|---|---:|---:|
| Identidade e roteamento | 10,0 / 8,5 | 9,5 |
| Planejamento | — | 10,0* |
| Conhecimentos técnicos | 9,5 | 9,5* |
| Análise de vulnerabilidades | 9,0 | 9,4 |
| Integração geral | 9,5 | 9,6 |

### Resultados consolidados

| Indicador | Resultado |
|---|---:|
| Avaliações iniciais | 5 |
| Retestes | 5 |
| Total de avaliações | 10 |
| Média inicial | 9,30 |
| Média dos retestes | 9,60 |
| Skills personalizadas | 2 |
| Bases de conhecimento especializadas | 4 |

*Dois retestes foram avaliados parcialmente.*

Os resultados representam avaliações qualitativas das respostas do agente. Os cenários não foram necessariamente idênticos e não constituem um benchmark controlado, uma auditoria independente ou uma certificação de segurança.

[Consultar metodologia e resultados completos](docs/validation.md)

## 🔬 Laboratório educacional

O projeto contém um exemplo de código intencionalmente vulnerável para atividades de análise estática.

```text
examples/
└── vulnerable/
    ├── insecure_login.py
    └── README.md
```

O exemplo aborda problemas relacionados a SQL Injection, autenticação, validação de entrada e gerenciamento de conexões.

**Atenção:** o código possui finalidade exclusivamente educacional e não deve ser utilizado em produção.

[Consultar documentação do laboratório](examples/vulnerable/README.md)

---

## 🤖 O DIO Agent original

O DIO Agent é um agente de inteligência artificial desenvolvido pela Digital Innovation One para acompanhar estudantes em sua jornada de aprendizado.

Ele conhece as experiências educacionais da DIO, incluindo Bootcamps, Formações, Cursos e Desafios, auxiliando no estudo, na prática e no planejamento de carreira.

Esta especialização busca preservar essas características originais.

### Conceitos importantes

- **Agente de IA:** sistema que utiliza inteligência artificial, instruções e ferramentas para auxiliar na realização de objetivos.
- **Harness:** ambiente responsável pela execução e interação com o agente.
- **Skill:** conjunto de instruções especializadas que orienta o agente na realização de determinada atividade.

[Consultar glossário original](docs/glossary.md)

## 🚀 Como começar

### 1. Instale um harness

O projeto original apresenta suporte a diferentes ambientes de execução.

| Harness | Documentação oficial |
|---|---|
| Google Antigravity | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

Esta especialização foi desenvolvida e avaliada utilizando Hermes Agent no Windows.

A compatibilidade das modificações com os demais ambientes ainda não foi validada.

### 2. Obtenha o projeto

O repositório original está disponível em:

https://github.com/digitalinnovationone/dio-agent

Para utilizar esta especialização, obtenha uma cópia autorizada da versão modificada.

Abra o PowerShell na raiz do projeto, onde está localizado o arquivo AGENTS.md.

### 3. Configure a integração com Hermes

Verifique a instalação:

```powershell
hermes --version
```

Verifique a raiz Git:

```powershell
git rev-parse --show-toplevel
```

Caso tenha obtido o projeto por ZIP e ainda não exista um repositório Git:

```powershell
git init
```

Verifique se os caminhos de integração já existem:

```powershell
Test-Path .\.agents
Test-Path .\.agents\skills
```

Caso não existam, crie a estrutura:

```powershell
New-Item -ItemType Directory -Path .\.agents
```

```powershell
New-Item -ItemType Junction -Path .\.agents\skills -Target (Resolve-Path .\skills).Path
```

Revise as instruções e skills antes de registrar a confiança do projeto:

```powershell
hermes skills trust (Get-Location).Path
```

Inicie o agente:

```powershell
hermes
```

Para informações detalhadas e resolução de problemas, consulte o [guia de integração](docs/hermes-integration.md).

## 🧩 Skills originais preservadas

| Skill | Finalidade |
|---|---|
| [study-plan](skills/study-plan/SKILL.md) | Planejamento de estudos |
| [unblock-challenge](skills/unblock-challenge/SKILL.md) | Orientação em desafios |
| [explain-concept](skills/explain-concept/SKILL.md) | Explicação de conceitos |
| [web-search](skills/web-search/SKILL.md) | Pesquisa de informações |
| [portfolio-review](skills/portfolio-review/SKILL.md) | Avaliação de portfólio |
| [ai-builder-path](skills/ai-builder-path/SKILL.md) | Orientação na carreira AI Builder |

A pesquisa web depende das ferramentas disponíveis no ambiente de execução.

Consulte também o [guia original de integração com You.com](docs/youcom-mcp.md).

## 💬 Exemplos de prompts

### Aprendizado em Cibersegurança

```text
Quero iniciar minha carreira em Cibersegurança.

Tenho conhecimentos básicos de Python e Linux.
Disponho de 3 horas por dia e orçamento zero.

Monte uma trilha progressiva de aprendizado,
incluindo fundamentos, laboratórios e projetos.
```

### Análise de vulnerabilidades

```text
Analise este código Python desenvolvido
para um laboratório local autorizado.

Identifique vulnerabilidades, explique suas causas,
classifique os riscos e proponha correções.

Diferencie resultados confirmados de hipóteses.
Não execute o código.
```

### Desenvolvimento seguro

```text
Quero desenvolver uma aplicação Flask com SQLite.

Oriente a arquitetura, autenticação, autorização,
modelagem de ameaças e testes de segurança.

Atue como mentor, sem entregar o projeto pronto.
```

### Construção de portfólio

```text
Quero construir um portfólio de AppSec.

Tenho conhecimentos básicos de programação,
72 horas disponíveis e orçamento zero.

Proponha um projeto viável, com entregáveis,
critérios de conclusão e publicação segura.
```

### Plano de estudos DIO

```text
Quero montar um plano de estudos.

Meu objetivo:
Meu Bootcamp ou Formação:
Meu nível atual:
Tempo disponível:

Organize meu aprendizado de forma progressiva.
```

### Destravar um desafio

```text
Estou travado em um desafio da DIO.

O que o desafio pede:
Onde encontrei dificuldade:
Meu código:

Ajude-me a compreender o problema
sem entregar a resposta pronta.
```

## 📂 Estrutura do projeto

```text
dio-agent/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── .gitignore
├── agent/
│   ├── persona.md
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       ├── cybersecurity-fundamentals.md
│       ├── web-security.md
│       ├── network-security.md
│       └── security-tools.md
├── skills/
│   ├── README.md
│   ├── ai-builder-path/
│   ├── explain-concept/
│   ├── portfolio-review/
│   ├── study-plan/
│   ├── unblock-challenge/
│   ├── web-search/
│   ├── cybersecurity-learning/
│   └── vulnerability-analysis/
├── examples/
│   └── vulnerable/
│       ├── insecure_login.py
│       └── README.md
└── docs/
    ├── glossary.md
    ├── youcom-mcp.md
    ├── architecture.md
    ├── validation.md
    ├── hermes-integration.md
    └── security.md
```

A pasta local `.agents/` é criada durante a configuração da integração e não deve ser versionada.

## 📑 Documentação técnica

| Documento | Descrição |
|---|---|
| [Arquitetura](docs/architecture.md) | Organização e funcionamento conceitual |
| [Validação](docs/validation.md) | Metodologia, testes e resultados |
| [Integração Hermes](docs/hermes-integration.md) | Configuração e diagnóstico |
| [Segurança](docs/security.md) | Princípios e uso responsável |
| [Laboratório](examples/vulnerable/README.md) | Exemplos educacionais |
| [Glossário](docs/glossary.md) | Conceitos do projeto original |

## 🔐 Segurança e responsabilidade

O projeto possui finalidade educacional.

Atividades práticas de segurança devem ser realizadas exclusivamente em ambientes próprios, isolados ou expressamente autorizados.

As respostas do agente devem ser verificadas antes de sua utilização em ambientes reais.

O agente não substitui auditorias profissionais, testes especializados ou revisão humana.

## ⚠️ Limitações

- Dependência das capacidades do modelo de linguagem.
- Possibilidade de respostas incorretas ou desatualizadas.
- Avaliação experimental e qualitativa.
- Ausência de benchmark automatizado.
- Ausência de auditoria independente.
- Compatibilidade da integração validada apenas no ambiente Windows utilizado.
- Possibilidade de inconsistências na renderização de código.
- Necessidade de atualização periódica das referências.
- Controles de qualidade orientados por instruções, sem garantia determinística.

## 🛣️ Roadmap

- [x] Especialização da personalidade do agente.
- [x] Desenvolvimento de skills de Cibersegurança.
- [x] Desenvolvimento de bases de conhecimento.
- [x] Aprimoramento do roteamento de competências.
- [x] Integração nativa com Hermes.
- [x] Avaliação inicial e retestes.
- [x] Organização do laboratório educacional.
- [x] Documentação técnica.
- [ ] Automação dos testes de comportamento.
- [ ] Avaliação comparativa entre modelos.
- [ ] Validação em Linux e macOS.
- [ ] Aprimoramento dos mecanismos de avaliação.
- [ ] Expansão dos laboratórios AppSec.

## 👨‍💻 Autor da especialização

**Rafael Henrique Nogueira Alves**

Graduado em Sistemas de Informação, com interesse em Cibersegurança, Application Security, Inteligência Artificial e desenvolvimento de soluções tecnológicas.

GitHub: https://github.com/henryupdown-dev

## 🤝 Créditos e contribuições

O projeto original DIO Agent foi desenvolvido pela Digital Innovation One e seus colaboradores.

- DIO: https://dio.me
- Projeto original: https://github.com/digitalinnovationone/dio-agent
- Hermes Agent: https://hermes-agent.nousresearch.com/

Esta especialização constitui uma contribuição educacional independente e não representa uma edição oficial ou certificada pela DIO ou pelos desenvolvedores do Hermes.

Para contribuir com o projeto original, consulte seu [guia de criação de skills](skills/README.md) e os procedimentos de contribuição do repositório oficial.

## 📜 Licenciamento

Os direitos sobre o conteúdo original pertencem aos seus respectivos titulares.

A utilização, modificação e redistribuição devem respeitar as condições de licenciamento e autorização aplicáveis ao projeto original.

Nenhuma licença adicional é atribuída ao conteúdo original por esta especialização.

---

**Aprender. Investigar. Proteger. Evoluir.**