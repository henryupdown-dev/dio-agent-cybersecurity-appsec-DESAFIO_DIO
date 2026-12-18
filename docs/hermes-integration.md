# Integração Nativa com Hermes Agent

## 1. Objetivo

Integrar as skills do DIO Agent ao mecanismo nativo de descoberta e carregamento de competências do Hermes Agent, preservando a estrutura original do projeto e evitando a duplicação de arquivos.

## 2. Ambiente utilizado

| Componente | Configuração |
|---|---|
| Sistema operacional | Windows |
| Terminal | PowerShell |
| Hermes Agent | v1.0.6 |
| Python | 3.14.9 |
| Controle de versão | Git |
| Mecanismo de integração | Windows Junction |

As versões correspondem ao ambiente utilizado durante o desenvolvimento.

## 3. Problema inicial

As skills personalizadas estavam disponíveis no diretório `skills/`, mas não eram reconhecidas pelo mecanismo nativo de carregamento do Hermes.

O agente conseguia consultar manualmente os arquivos SKILL.md, porém as chamadas nativas de descoberta e carregamento não identificavam as novas competências.

Skills afetadas:

- `cybersecurity-learning`
- `vulnerability-analysis`

## 4. Investigação técnica

A investigação foi realizada por meio de:

- Consulta aos comandos disponíveis no Hermes.
- Inspeção da estrutura de diretórios.
- Verificação das configurações de confiança do projeto.
- Testes de descoberta e carregamento de skills.
- Inspeção do código-fonte local do Hermes.

Arquivos do Hermes consultados:

- `tools/skills_tool.py`
- `agent/skill_utils.py`

A investigação identificou que o mecanismo de descoberta de skills de projeto considerava os seguintes diretórios:

- `.hermes/skills`
- `.agents/skills`

Também foi identificado que, na versão analisada, a descoberta da raiz do projeto dependia da existência de um diretório ou arquivo `.git`.

## 5. Solução implementada

### 5.1. Preservação da estrutura original

O diretório `skills/` foi mantido como fonte principal das competências.

Foi criada uma Junction no Windows, permitindo que o Hermes acessasse essas mesmas skills pelo caminho esperado, sem duplicar seus arquivos.

Estrutura conceitual:

```text
dio-agent-main/
├── .git/
├── .agents/
│   └── skills/ --> Junction para skills/
├── agent/
├── docs/
├── examples/
├── skills/
├── .gitignore
├── AGENTS.md
└── README.md
```

### 5.2. Inicialização do Git

O projeto havia sido inicialmente obtido por meio de um arquivo ZIP, sem os metadados de um repositório Git.

A ausência do diretório `.git` impedia o reconhecimento da raiz do projeto pelo mecanismo investigado.

A inicialização do Git resolveu essa condição no ambiente testado.

## 6. Procedimento de configuração

Os comandos abaixo devem ser executados no PowerShell, a partir da raiz do projeto.

### 6.1. Verificar o Hermes

```powershell
hermes --version
```

### 6.2. Verificar a raiz Git

```powershell
git rev-parse --show-toplevel
```

Caso o projeto tenha sido obtido por ZIP e ainda não seja um repositório Git:

```powershell
git init
```

Projetos obtidos por meio de git clone normalmente não precisam dessa inicialização.

### 6.3. Criar a estrutura de integração

Antes de criar a Junction, verifique se os caminhos já existem.

```powershell
Test-Path .\.agents
Test-Path .\.agents\skills
```

Caso ainda não existam:

```powershell
New-Item -ItemType Directory -Path .\.agents
```

```powershell
New-Item -ItemType Junction -Path .\.agents\skills -Target (Resolve-Path .\skills).Path
```

Não substitua diretórios existentes sem verificar seu conteúdo.

### 6.4. Verificar a Junction

```powershell
Get-Item .\.agents\skills |
    Select-Object Name, LinkType, Target
```

```powershell
Get-ChildItem .\.agents\skills -Directory
```

### 6.5. Registrar a confiança do projeto

Antes de confiar em um projeto, revise suas instruções e skills.

```powershell
hermes skills trust (Get-Location).Path
```

A confiança deve ser concedida somente a projetos cujo conteúdo tenha sido revisado.

### 6.6. Iniciar uma nova sessão

Inicie o Hermes a partir da raiz do projeto:

```powershell
hermes
```

Solicite ao agente que utilize os mecanismos nativos de descoberta e carregamento para verificar as skills personalizadas.

## 7. Correção dos metadados das skills

Durante os testes, foi identificada uma inconsistência na apresentação das descrições das skills personalizadas.

Os arquivos SKILL.md apresentavam uma linha em branco antes do delimitador inicial do frontmatter YAML.

A formatação foi ajustada para que o delimitador inicial estivesse na primeira linha e a descrição fosse delimitada por aspas.

Exemplo:

```yaml
---
name: vulnerability-analysis
description: "Orientação para análise e correção de vulnerabilidades."
---
```

Após os ajustes, as descrições passaram a ser apresentadas corretamente pelo mecanismo nativo.

Como duas alterações foram realizadas simultaneamente, não foi determinado isoladamente qual delas era responsável pela inconsistência.

## 8. Resultados da integração

| Indicador | Antes | Depois |
|---|---|---|
| Descoberta de cybersecurity-learning | Não reconhecida | Reconhecida |
| Descoberta de vulnerability-analysis | Não reconhecida | Reconhecida |
| Carregamento nativo das skills | Falha | Sucesso |
| Consulta manual como alternativa | Necessária | Não necessária nos testes nativos |
| Descrição das skills | Inconsistente | Corrigida |

Nos testes realizados, as duas skills personalizadas foram reconhecidas e carregadas pelo mecanismo nativo do Hermes.

A categoria das skills permaneceu sem classificação específica, sem impedir seu carregamento.

## 9. Controle de versão

A Junction utiliza um caminho absoluto associado ao ambiente local.

Por esse motivo, o diretório `.agents/` foi incluído no arquivo `.gitignore`:

```gitignore
.agents/
```

Os arquivos reais permanecem no diretório `skills/`.

Para verificar a regra:

```powershell
git check-ignore -v .agents/skills
```

Essa abordagem evita versionar a Junction local e mantém os arquivos originais das skills disponíveis para distribuição, respeitando as condições de licenciamento aplicáveis.

## 10. Diagnóstico de problemas

Caso as skills não sejam reconhecidas:

1. Verifique se o Hermes foi iniciado na raiz do projeto.
2. Confirme a existência do diretório `.git`.
3. Verifique o destino da Junction.
4. Confirme a existência dos arquivos SKILL.md.
5. Revise a formatação do frontmatter YAML.
6. Verifique se o projeto está registrado como confiável.
7. Inicie uma nova sessão.
8. Teste a descoberta e o carregamento nativos.

Não considere uma skill carregada nativamente apenas porque seu arquivo foi consultado manualmente.

## 11. Limitações

- O procedimento foi validado em ambiente Windows.
- A integração foi testada com Hermes Agent v1.0.6.
- Versões futuras podem modificar os mecanismos de descoberta.
- A Junction não é diretamente portável para outros sistemas operacionais.
- A integração não garante a seleção correta de skills em todas as solicitações.
- Não foram realizados testes de compatibilidade em Linux ou macOS.
- Não foram realizadas alterações no código-fonte do Hermes.

## 12. Conclusão

A integração permitiu utilizar as competências especializadas por meio dos mecanismos nativos do Hermes, preservando a estrutura original do DIO Agent.

O processo envolveu investigação de código-fonte, diagnóstico de configuração, identificação da causa raiz, integração de componentes e validação experimental da solução.