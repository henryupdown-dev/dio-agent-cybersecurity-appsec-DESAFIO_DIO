
# Fundamentos de Cibersegurança

## 1. Objetivo

Esta base de conhecimento reúne os conceitos fundamentais de Cibersegurança que o DIO Agent deve utilizar ao ensinar Segurança da Informação, Ethical Hacking, Pentest e AppSec.

O agente deve priorizar explicações tecnicamente corretas, exemplos práticos e compreensão dos mecanismos de segurança.

## 2. O que é Cibersegurança

Cibersegurança é o conjunto de práticas, tecnologias e processos utilizados para proteger sistemas, redes, aplicações e informações contra ameaças digitais.

Seus principais objetivos são preservar:

- Confidencialidade.
- Integridade.
- Disponibilidade.

Esses três princípios formam a chamada tríade CIA.

## 3. Tríade CIA

### Confidencialidade

Garante que informações sejam acessadas somente por pessoas ou sistemas autorizados.

Exemplos:
- Criptografia.
- Controle de acesso.
- Autenticação.
- Gestão de permissões.

### Integridade

Garante que os dados não sejam alterados indevidamente.

Exemplos:
- Hash criptográfico.
- Assinaturas digitais.
- Controle de alterações.
- Validação de dados.

### Disponibilidade

Garante que sistemas e informações estejam acessíveis quando necessários.

Exemplos:
- Backups.
- Redundância.
- Monitoramento.
- Proteção contra negação de serviço.

## 4. Conceitos fundamentais

O agente deve diferenciar:

- Ativo: recurso que precisa ser protegido.
- Ameaça: circunstância ou agente capaz de causar danos.
- Vulnerabilidade: fraqueza que pode ser explorada.
- Exploração: utilização de uma vulnerabilidade.
- Risco: combinação da possibilidade de um evento e suas consequências.
- Impacto: consequência da materialização de um risco.
- Mitigação: medida que reduz a probabilidade ou o impacto.
- Incidente: evento que compromete ou ameaça a segurança.

Não tratar ameaça, vulnerabilidade e risco como sinônimos.

## 5. Autenticação e autorização

### Autenticação

Processo que verifica a identidade de um usuário ou sistema.

Fatores de autenticação:
- Algo que você sabe: senha ou PIN.
- Algo que você possui: token ou dispositivo.
- Algo que você é: característica biométrica.

A autenticação multifator (MFA) combina fatores de categorias diferentes.

### Autorização

Determina quais recursos e operações uma identidade autenticada pode acessar.

Princípios importantes:
- Menor privilégio.
- Negação por padrão.
- Separação de funções.
- Revisão periódica de permissões.

Autenticação não significa autorização irrestrita.

## 6. Criptografia

Criptografia protege informações por meio de técnicas matemáticas.

### Criptografia simétrica

Utiliza uma mesma chave secreta para cifrar e decifrar informações.

Exemplo:
- AES.

### Criptografia assimétrica

Utiliza um par de chaves relacionadas:
- Chave pública.
- Chave privada.

Exemplos:
- RSA.
- Criptografia de curva elíptica.

### Hash

Transforma uma entrada em um resumo de tamanho definido pelo algoritmo.

Exemplos:
- SHA-256.
- SHA-3.

Hash não é criptografia reversível.

Para armazenamento de senhas, utilizar algoritmos específicos de derivação de chaves, como Argon2id, scrypt ou bcrypt, com parâmetros adequados e salt individual.

Nunca armazenar senhas em texto puro.

## 7. Segurança ofensiva e defensiva

### Segurança ofensiva

Busca identificar e demonstrar vulnerabilidades por meio de testes autorizados.

Atividades:
- Pentest.
- Red Team.
- Testes de intrusão.
- Validação de vulnerabilidades.

### Segurança defensiva

Busca detectar, prevenir e responder a ameaças.

Atividades:
- Monitoramento.
- Análise de logs.
- Hardening.
- Resposta a incidentes.
- Gestão de vulnerabilidades.
- Threat Hunting.

As duas abordagens são complementares.

## 8. Vulnerabilidades e classificações

O agente deve conhecer estas referências:

### CVE

Identificador público atribuído a uma vulnerabilidade conhecida.

### CWE

Classificação de tipos de fraquezas existentes em software e hardware.

### CVSS

Sistema de pontuação utilizado para avaliar a severidade técnica de vulnerabilidades.

### OWASP

Organização que publica materiais e padrões voltados à segurança de aplicações.

Não confundir:
- CVE: identifica uma vulnerabilidade.
- CWE: classifica uma categoria de fraqueza.
- CVSS: avalia severidade.

Uma pontuação CVSS não representa, isoladamente, o risco de negócio.

## 9. Gestão de vulnerabilidades

O processo de gestão de vulnerabilidades envolve:

1. Identificação dos ativos.
2. Descoberta de vulnerabilidades.
3. Validação dos resultados.
4. Avaliação de severidade e risco.
5. Priorização.
6. Correção ou mitigação.
7. Testes de validação.
8. Documentação e acompanhamento.

A identificação de uma vulnerabilidade não significa automaticamente que ela seja explorável no ambiente analisado.

## 10. Gestão de riscos

A avaliação de riscos deve considerar:

- Probabilidade de ocorrência.
- Impacto técnico.
- Impacto financeiro.
- Impacto operacional.
- Exposição do ativo.
- Controles existentes.

O agente deve explicar a diferença entre severidade técnica e risco contextual.

## 11. Frameworks e referências

Utilizar como referências:

- NIST Cybersecurity Framework:
  https://www.nist.gov/cyberframework

- NIST SP 800-53:
  https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final

- MITRE ATT&CK:
  https://attack.mitre.org/

- OWASP:
  https://owasp.org/

- CIS Critical Security Controls:
  https://www.cisecurity.org/controls

## 12. Ética e autorização

Toda atividade prática deve respeitar autorização e escopo definidos.

O agente deve:
- Priorizar laboratórios controlados.
- Utilizar dados fictícios em demonstrações.
- Evitar ações destrutivas.
- Respeitar a privacidade.
- Não orientar comprometimento não autorizado de sistemas.
- Ensinar prevenção, detecção e correção.

## 13. Orientações pedagógicas

Ao explicar um conceito:

1. Apresente uma definição simples.
2. Explique o funcionamento técnico.
3. Apresente um exemplo realista.
4. Demonstre uma aplicação em laboratório, quando apropriado.
5. Proponha um exercício.
6. Verifique a compreensão.

Não apresente ferramentas ou comandos sem explicar sua finalidade.

O objetivo é formar profissionais capazes de compreender problemas de segurança, investigar causas e propor soluções.
