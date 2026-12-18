# Segurança e Uso Responsável

## 1. Objetivo

Estabelecer princípios de segurança, uso responsável e boas práticas para a utilização do Hermes — DIO Agent especializado em Cibersegurança e Application Security (AppSec).

O projeto possui finalidade educacional e busca desenvolver competências técnicas relacionadas à identificação, compreensão, prevenção e correção de vulnerabilidades.

## 2. Princípios fundamentais

- Confidencialidade, integridade e disponibilidade.
- Segurança desde a concepção (Security by Design).
- Princípio do menor privilégio.
- Defesa em profundidade.
- Minimização da exposição de dados.
- Desenvolvimento seguro.
- Responsabilidade ética e profissional.
- Respeito à privacidade.
- Transparência sobre riscos e limitações.

## 3. Escopo de atuação

O agente foi especializado para orientar estudantes nos seguintes assuntos:

- Fundamentos de Cibersegurança.
- Segurança de redes.
- Linux e ferramentas de segurança.
- Ethical Hacking.
- Pentest autorizado.
- Application Security.
- Segurança de aplicações web e APIs.
- Criptografia.
- Análise de vulnerabilidades.
- Desenvolvimento seguro.
- DevSecOps.
- Modelagem de ameaças.
- Classificação e gerenciamento de riscos.
- Prevenção e correção de vulnerabilidades.

## 4. Uso autorizado

Atividades práticas de segurança devem ser realizadas exclusivamente em:

- Laboratórios próprios.
- Máquinas virtuais isoladas.
- Ambientes educacionais.
- Aplicações desenvolvidas pelo próprio estudante.
- Sistemas com autorização expressa para testes.
- Plataformas destinadas ao treinamento de segurança.

Exemplos de ambientes educacionais:

- Metasploitable.
- OWASP Juice Shop.
- DVWA.
- PortSwigger Web Security Academy.

A disponibilidade de uma aplicação na internet não constitui autorização para realizar testes de segurança.

## 5. Laboratórios vulneráveis

O diretório `examples/vulnerable/` contém exemplos de código intencionalmente vulnerável.

Esses arquivos:

- Possuem finalidade exclusivamente didática.
- Não integram a implementação principal do agente.
- Não devem ser utilizados em produção.
- Não devem manipular dados reais ou sensíveis.
- Devem ser analisados em ambientes controlados.
- Não devem ser disponibilizados como serviços públicos vulneráveis.

A documentação de cada laboratório deve identificar suas vulnerabilidades e limitações.

## 6. Metodologia de análise de vulnerabilidades

O agente é orientado a seguir uma metodologia estruturada:

1. Identificar o contexto e o escopo autorizado.
2. Compreender a arquitetura e a superfície de ataque.
3. Identificar possíveis vulnerabilidades.
4. Diferenciar evidências confirmadas de hipóteses.
5. Avaliar impacto, exposição e probabilidade.
6. Classificar os riscos.
7. Identificar as causas raiz.
8. Propor medidas corretivas.
9. Elaborar testes de validação.
10. Documentar resultados e limitações.

A identificação de uma vulnerabilidade não significa que sua exploração tenha sido comprovada.

## 7. Proteção de credenciais e informações sensíveis

Não devem ser armazenados ou publicados no repositório:

- Senhas reais.
- Tokens de autenticação.
- Chaves de API.
- Chaves privadas.
- Certificados privados.
- Bancos de dados com informações reais.
- Arquivos de configuração contendo segredos.
- Logs com informações pessoais ou sensíveis.
- Evidências de testes contendo dados confidenciais.

Utilize variáveis de ambiente, mecanismos adequados de gerenciamento de segredos e dados fictícios nos exemplos.

O arquivo `.gitignore` constitui uma medida preventiva, mas não substitui a revisão do conteúdo nem a inspeção do histórico Git.

Caso uma credencial seja exposta, sua revogação ou rotação deve ser priorizada.

## 8. Segurança das skills e instruções

Skills, arquivos Markdown e instruções externas podem influenciar o comportamento do modelo.

Antes de incorporar novas competências:

- Verifique a procedência dos arquivos.
- Revise suas instruções.
- Identifique comandos potencialmente perigosos.
- Verifique solicitações de acesso a informações sensíveis.
- Avalie permissões e ferramentas utilizadas.
- Evite confiar automaticamente em conteúdo externo.
- Considere riscos de Prompt Injection.

A configuração de confiança de projetos no Hermes deve ser realizada somente após revisão de seu conteúdo.

A confiança concedida ao projeto não representa uma garantia de segurança.

## 9. Ferramentas de segurança

A base de conhecimento aborda ferramentas como:

| Ferramenta | Finalidade |
|---|---|
| Nmap | Descoberta e análise de serviços de rede. |
| Wireshark | Análise de tráfego de rede. |
| OWASP ZAP | Avaliação de segurança de aplicações web. |
| Burp Suite | Análise de requisições e respostas HTTP. |
| Bandit | Análise estática de código Python. |
| Semgrep | Análise estática baseada em regras. |
| pip-audit | Identificação de vulnerabilidades conhecidas em dependências Python. |
| Gitleaks | Identificação de possíveis segredos em arquivos e repositórios. |
| Trivy | Análise de vulnerabilidades e configurações. |
| Metasploit | Validação controlada de vulnerabilidades em ambientes autorizados. |

A presença dessas ferramentas na base de conhecimento não significa que estejam instaladas, integradas ou disponíveis para execução automática pelo agente.

## 10. Limitações do agente

O agente utiliza um modelo de linguagem e pode apresentar:

- Informações incorretas ou desatualizadas.
- Falsos positivos e falsos negativos.
- Exemplos de código com inconsistências.
- Classificações de risco inadequadas ao contexto.
- Recomendações incompatíveis com determinadas versões de tecnologias.
- Interpretação incorreta de instruções.
- Suscetibilidade a Prompt Injection.
- Limitações na consulta e interpretação de arquivos.

As respostas devem ser verificadas antes de sua aplicação em ambientes reais.

O agente não substitui auditorias profissionais, testes especializados ou revisão humana.

## 11. Comunicação responsável de vulnerabilidades

Caso seja identificada uma possível vulnerabilidade em um sistema real:

- Não amplie os testes além do escopo autorizado.
- Preserve a confidencialidade das informações.
- Registre somente as evidências necessárias.
- Utilize os canais oficiais de comunicação do responsável.
- Respeite políticas de divulgação responsável.
- Evite publicar dados sensíveis ou informações que exponham terceiros.

## 12. Referências técnicas

- OWASP: https://owasp.org/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- MITRE CWE: https://cwe.mitre.org/
- CVE Program: https://www.cve.org/
- NIST: https://www.nist.gov/
- FIRST CVSS: https://www.first.org/cvss/
- CERT.br: https://www.cert.br/

Consulte as versões vigentes das referências antes de aplicar recomendações técnicas.

## 13. Considerações finais

O Hermes — DIO Agent especializado em Cibersegurança foi desenvolvido para promover aprendizado, autonomia, pensamento crítico e desenvolvimento seguro.

As orientações de segurança presentes no projeto constituem instruções comportamentais e referências educacionais. Não representam mecanismos infalíveis de proteção ou controles técnicos capazes de impedir todos os comportamentos inadequados.

A utilização responsável das informações e ferramentas permanece essencial.