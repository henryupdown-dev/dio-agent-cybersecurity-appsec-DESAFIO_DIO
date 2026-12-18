# Arquitetura do Hermes — DIO Agent

## 1. Visão geral

Este projeto consiste em uma especialização do DIO Agent para Cibersegurança e Application Security (AppSec), utilizando o Hermes Agent como ambiente de execução.

A proposta preserva a identidade original do agente como mentor educacional, ampliando suas competências técnicas e sua capacidade de orientar estudantes na área de segurança da informação.

A especialização foi realizada por meio de engenharia de contexto, instruções comportamentais, skills, bases de conhecimento e mecanismos de controle de qualidade, sem fine-tuning do modelo de linguagem.

## 2. Objetivos da arquitetura

- Preservar a identidade educacional do DIO Agent.
- Ampliar suas competências em Cibersegurança e AppSec.
- Organizar conhecimentos técnicos em módulos especializados.
- Permitir a combinação de múltiplas skills.
- Melhorar a precisão das respostas técnicas.
- Estimular a autonomia do estudante.
- Promover práticas responsáveis de segurança.
- Facilitar a manutenção e a expansão do projeto.

## 3. Arquitetura conceitual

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

O diagrama representa o funcionamento conceitual da solução, não uma sequência obrigatória de chamadas internas do Hermes.

## 4. Camadas da arquitetura

### 4.1. Ambiente de execução

O Hermes Agent é responsável pela interação com o estudante, utilização do modelo de linguagem, acesso às ferramentas disponíveis e carregamento das skills.

### 4.2. Camada de instruções

Arquivo principal: `AGENTS.md`.

Responsabilidades:

- Definir a missão do agente.
- Orientar seu comportamento.
- Estabelecer regras de consulta à base de conhecimento.
- Orientar a seleção e combinação de skills.
- Definir limites de atuação.
- Preservar a identidade educacional.

### 4.3. Camada de personalidade

Arquivo: `agent/persona.md`.

Responsável por orientar a identidade, linguagem, postura, princípios educacionais e especialização técnica do agente.

### 4.4. Camada de competências

Diretório: `skills/`.

As skills representam conjuntos de instruções especializadas para orientar a realização de determinadas atividades.

#### Skills originais do projeto

| Skill | Finalidade |
|---|---|
| ai-builder-path | Orientação na carreira de inteligência artificial. |
| explain-concept | Explicação de conceitos técnicos. |
| portfolio-review | Avaliação e orientação de portfólio. |
| study-plan | Elaboração de planos de estudo. |
| unblock-challenge | Apoio na resolução de desafios. |
| web-search | Pesquisa de informações externas. |

#### Skills desenvolvidas na especialização

| Skill | Finalidade |
|---|---|
| cybersecurity-learning | Ensino e orientação em Cibersegurança, Linux, redes, Pentest e AppSec. |
| vulnerability-analysis | Identificação, análise, classificação e correção de vulnerabilidades. |

O ambiente Hermes também pode disponibilizar outras skills próprias, independentemente das oito skills locais catalogadas neste projeto.

### 4.5. Camada de conhecimento

Diretório: `agent/knowledge/`.

#### Conhecimentos originais

- `dio-platform.md`
- `learning-experiences.md`

#### Conhecimentos especializados

| Arquivo | Conteúdo |
|---|---|
| cybersecurity-fundamentals.md | Fundamentos de segurança, criptografia, autenticação, riscos e vulnerabilidades. |
| web-security.md | Segurança web, OWASP, APIs e desenvolvimento seguro. |
| network-security.md | Protocolos, redes, ameaças e mecanismos de proteção. |
| security-tools.md | Ferramentas de análise, testes, monitoramento e desenvolvimento seguro. |

Os arquivos Markdown funcionam como referências contextuais consultadas pelo agente conforme a necessidade.

Não foi implementado um banco vetorial ou mecanismo dedicado de RAG nesta especialização.

### 4.6. Camada de controle de qualidade

Foram adicionadas instruções de revisão técnica e planejamento para melhorar:

- Precisão conceitual.
- Compatibilidade tecnológica.
- Classificação de vulnerabilidades.
- Consistência de exemplos de código.
- Validação de correções.
- Consistência matemática de cronogramas.
- Viabilidade dos planos de estudo.
- Transparência sobre limitações.

Esses controles são orientações fornecidas ao modelo, não mecanismos determinísticos de validação automática.

## 5. Roteamento de competências

O agente é orientado a identificar o objetivo principal da solicitação, selecionar skills relevantes, consultar conhecimentos complementares e integrar as informações na resposta.

Exemplos:

| Solicitação | Combinação de skills |
|---|---|
| Plano de estudos em AppSec | study-plan + cybersecurity-learning |
| Análise de código vulnerável | vulnerability-analysis + explain-concept |
| Construção de portfólio | portfolio-review + cybersecurity-learning |
| Projeto de desenvolvimento seguro | study-plan + vulnerability-analysis |
| Pesquisa sobre vulnerabilidades | vulnerability-analysis + web-search |

As combinações são orientativas e podem variar conforme o contexto.

## 6. Integração nativa com Hermes

A integração local utiliza a descoberta de skills de projeto pelo Hermes.

No ambiente Windows utilizado durante o desenvolvimento, foi criada uma Junction em `.agents/skills`, apontando para o diretório `skills/`.

Essa abordagem evita a duplicação dos arquivos e preserva a estrutura original do DIO Agent.

A Junction é específica do ambiente local e não deve ser versionada no Git.

Os procedimentos de configuração e diagnóstico serão documentados em `hermes-integration.md`.

## 7. Laboratório educacional

Diretório: `examples/vulnerable/`.

Contém exemplos de código intencionalmente vulnerável, destinados à análise estática e à avaliação das competências especializadas.

Os exemplos são independentes da implementação principal do agente e não devem ser utilizados em produção.

## 8. Limitações da arquitetura

- As respostas dependem das capacidades do modelo de linguagem utilizado.
- Instruções e skills não garantem respostas sempre corretas.
- A consulta aos arquivos depende dos mecanismos de descoberta e acesso do ambiente.
- A análise de código não substitui testes executados em ambiente controlado.
- A classificação de riscos depende do contexto.
- As bases de conhecimento precisam de atualização periódica.
- Os controles de qualidade não substituem revisão humana.
- A especialização não modifica os parâmetros internos do modelo.

## 9. Origem e contribuições

Projeto original: DIO Agent — Digital Innovation One.

Repositório de origem:

https://github.com/digitalinnovationone/dio-agent

Contribuições desta especialização:

- Desenvolvimento de duas skills de Cibersegurança e AppSec.
- Criação de quatro arquivos de conhecimento especializado.
- Ampliação das instruções e da personalidade do agente.
- Aprimoramento do roteamento de competências.
- Implementação de instruções de controle de qualidade.
- Configuração da integração nativa com Hermes.
- Elaboração de testes e retestes de comportamento.
- Organização de laboratório educacional.
- Documentação técnica da solução.

A publicação e redistribuição do conteúdo original devem respeitar os direitos de seus respectivos titulares e as condições de licenciamento aplicáveis.