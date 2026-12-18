# Laboratório de Análise de Vulnerabilidades

## Objetivo

Este diretório contém exemplos de código intencionalmente vulnerável, destinados ao aprendizado de Cibersegurança e Application Security (AppSec).

Os exemplos podem ser utilizados para avaliar a capacidade do Hermes — DIO Agent de identificar, explicar, classificar e propor correções para vulnerabilidades.

## Arquivo disponível

### insecure_login.py

Exemplo de autenticação desenvolvido em Python com SQLite.

**Vulnerabilidades e problemas abordados:**

- SQL Injection — CWE-89.
- Possível armazenamento inadequado de senhas.
- Ausência de validação de entrada.
- Ausência de tratamento de exceções.
- Gerenciamento inadequado de conexões em caso de erro.
- Seleção desnecessária de todas as colunas da tabela.

## Competências avaliadas

- Análise estática de código.
- Identificação de vulnerabilidades.
- Classificação de riscos.
- Identificação de causas raiz.
- Desenvolvimento seguro.
- Proposição de medidas corretivas.
- Elaboração de testes de segurança e regressão.

## Skills relacionadas

- `vulnerability-analysis`
- `cybersecurity-learning`

## Aviso de segurança

O código disponibilizado neste diretório é intencionalmente vulnerável e possui finalidade exclusivamente educacional.

Não deve ser utilizado em ambientes de produção, sistemas reais ou aplicações que manipulem dados sensíveis.

Qualquer teste deverá ocorrer em ambiente local, isolado e devidamente autorizado, utilizando dados fictícios.

## Limitações

O exemplo não constitui uma aplicação completa de autenticação. A análise é baseada no código-fonte, sem comprovação de exploração ou execução de testes.

Este laboratório é independente da implementação principal do agente.