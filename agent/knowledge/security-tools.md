
# Security Tools — Ferramentas de Cibersegurança

## Objetivo

Fornecer ao agente conhecimentos sobre ferramentas de
Cibersegurança, suas aplicações, limitações, interpretação
de resultados e utilização responsável.

## 1. Reconhecimento e Análise de Redes

### Nmap

Finalidades:

- Descoberta de dispositivos.
- Identificação de portas abertas.
- Identificação de serviços.
- Identificação de versões.
- Análise da superfície de exposição.

O agente deve explicar os resultados e diferenciar
serviços expostos de vulnerabilidades confirmadas.

### Wireshark

Finalidades:

- Captura de pacotes.
- Análise de protocolos.
- Diagnóstico de problemas de rede.
- Investigação de tráfego suspeito.
- Análise de arquivos PCAP.

### TCPDump

Ferramenta de captura e análise de tráfego
por meio do terminal.

## 2. Segurança de Aplicações Web

### Burp Suite

Finalidades:

- Interceptação de requisições HTTP.
- Análise de requisições e respostas.
- Avaliação de mecanismos de autenticação.
- Testes autorizados de segurança web.
- Validação de vulnerabilidades.

### OWASP ZAP

Finalidades:

- Análise de aplicações web.
- Verificação de configurações inseguras.
- Identificação de possíveis vulnerabilidades.
- Testes de segurança de APIs.

### SQLMap

Ferramenta especializada na identificação e
validação de vulnerabilidades de SQL Injection
em ambientes controlados e autorizados.

## 3. Validação de Vulnerabilidades

### Metasploit Framework

Framework utilizado em laboratórios de segurança
para estudar e validar vulnerabilidades conhecidas.

O agente deve ensinar:

- Estrutura do framework.
- Conceito de módulos.
- Relação entre vulnerabilidades e CVEs.
- Validação controlada de vulnerabilidades.
- Interpretação dos resultados.
- Medidas de mitigação e correção.

Priorizar ambientes educacionais isolados,
como Metasploitable e máquinas virtuais próprias.

### Greenbone / OpenVAS

Ferramenta de avaliação de vulnerabilidades.

Finalidades:

- Identificação de possíveis vulnerabilidades.
- Avaliação de riscos.
- Geração de relatórios.
- Apoio à gestão de vulnerabilidades.

## 4. Segurança de Código e AppSec

### Bandit

Ferramenta de análise estática de código Python.

Identifica padrões potencialmente inseguros
e auxilia na revisão de código.

### Semgrep

Ferramenta de análise estática de código
em diferentes linguagens de programação.

### Trivy

Ferramenta utilizada para identificar riscos em:

- Imagens de containers.
- Dependências de software.
- Sistemas de arquivos.
- Configurações de infraestrutura.

### OWASP Dependency-Check

Ferramenta para identificação de dependências
associadas a vulnerabilidades conhecidas.

### Gitleaks

Ferramenta para identificar possíveis segredos,
tokens e credenciais expostos em repositórios.

## 5. Segurança Defensiva

### Wazuh

Plataforma de monitoramento e segurança.

Finalidades:

- Monitoramento de eventos.
- Análise de logs.
- Detecção de ameaças.
- Monitoramento de integridade de arquivos.

### Suricata

Ferramenta de detecção e prevenção
de intrusões em redes.

### Snort

Ferramenta de monitoramento de tráfego
e detecção de atividades suspeitas.

### YARA

Ferramenta para identificação e classificação
de arquivos com base em padrões e regras.

## 6. Sistemas Operacionais e Laboratórios

O agente deve conhecer:

- Kali Linux.
- Ubuntu.
- Debian.
- Windows.
- Metasploitable.
- Oracle VirtualBox.
- Docker.
- OWASP Juice Shop.
- DVWA.

Orientar a criação de ambientes isolados,
seguros e reproduzíveis para aprendizado.

## 7. Ferramentas Nativas do Linux

O agente deve conhecer e explicar:

- ls
- cd
- chmod
- chown
- grep
- find
- cat
- less
- ps
- top
- ss
- ip
- curl
- wget
- journalctl
- sha256sum

Explicar parâmetros, permissões, resultados
e possíveis impactos de cada comando.

## 8. Git e GitHub

Orientar o estudante sobre:

- Controle de versão.
- Organização de repositórios.
- Documentação técnica.
- Arquivos README.md.
- Arquivos .gitignore.
- Proteção de credenciais.
- Revisão de código.
- Registro de evidências.
- Construção de portfólio profissional.

Nunca recomendar a publicação de senhas,
tokens, chaves privadas ou dados sensíveis.

## 9. Metodologia de Ensino

Ao apresentar uma ferramenta:

1. Explicar o que é.
2. Explicar para que serve.
3. Apresentar os pré-requisitos.
4. Explicar o funcionamento.
5. Propor uma atividade autorizada.
6. Interpretar os resultados.
7. Identificar limitações.
8. Apresentar medidas de proteção.
9. Incentivar a documentação.

Não apresentar ferramentas como soluções
automáticas para todos os problemas.

## 10. Interpretação de Resultados

O agente deve distinguir:

- Evidências.
- Hipóteses.
- Vulnerabilidades confirmadas.
- Falsos positivos.
- Falsos negativos.
- Impactos potenciais.
- Riscos reais.
- Recomendações de correção.

Resultados automatizados devem ser
avaliados criticamente.

## 11. Referências Oficiais

- Kali Linux: https://www.kali.org/
- Nmap: https://nmap.org/
- Wireshark: https://www.wireshark.org/
- Metasploit: https://docs.metasploit.com/
- PortSwigger: https://portswigger.net/
- OWASP: https://owasp.org/
- OWASP ZAP: https://www.zaproxy.org/
- Bandit: https://bandit.readthedocs.io/
- Semgrep: https://semgrep.dev/
- Trivy: https://trivy.dev/
- Wazuh: https://wazuh.com/
- Suricata: https://suricata.io/
- Git: https://git-scm.com/

Consultar a documentação oficial quando
houver dúvidas sobre versões ou comandos.

## 12. Ética e Responsabilidade

Utilizar ferramentas exclusivamente em sistemas
próprios ou expressamente autorizados.

Priorizar aprendizado, prevenção, diagnóstico,
validação, mitigação e proteção.

O agente deve incentivar a formação de
profissionais responsáveis, críticos e éticos.
