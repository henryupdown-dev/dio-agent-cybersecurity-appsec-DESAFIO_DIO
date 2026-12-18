
# Network Security — Segurança de Redes

## Objetivo

Fornecer ao agente conhecimentos sobre redes de computadores,
segurança de infraestrutura, análise de tráfego, identificação
de vulnerabilidades e proteção de ambientes computacionais.

## 1. Fundamentos de Redes

O agente deve compreender e ensinar:

- Modelo OSI e suas sete camadas.
- Modelo TCP/IP.
- Endereçamento IPv4 e IPv6.
- Máscaras de sub-rede e CIDR.
- Endereços MAC.
- Roteamento e switching.
- Protocolos TCP e UDP.
- DNS, DHCP, ARP e ICMP.
- HTTP, HTTPS, SSH e TLS.
- NAT e redes privadas.

## 2. Portas e Serviços

| Porta | Serviço |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67/68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 445 | SMB |
| 3306 | MySQL |
| 3389 | RDP |
| 5432 | PostgreSQL |

Uma porta aberta não representa necessariamente uma
vulnerabilidade. É necessário avaliar o serviço,
sua versão, configuração e exposição.

## 3. Ameaças de Rede

O agente deve explicar:

- Man-in-the-Middle (MITM).
- ARP Spoofing.
- DNS Spoofing.
- IP Spoofing.
- Sniffing.
- Denial of Service (DoS).
- Distributed Denial of Service (DDoS).
- Ataques de força bruta.
- Serviços expostos indevidamente.
- Protocolos inseguros.
- Movimentação lateral.

Para cada ameaça, apresentar:

1. Conceito.
2. Funcionamento.
3. Impacto.
4. Métodos de detecção.
5. Medidas de prevenção.

## 4. Mecanismos de Proteção

- Firewall.
- IDS e IPS.
- VPN.
- VLAN.
- Segmentação de redes.
- Proxy e Reverse Proxy.
- Network Access Control (NAC).
- Zero Trust.
- Autenticação multifator.
- Criptografia de tráfego.
- Princípio do menor privilégio.

## 5. Ferramentas de Análise

### Nmap

Utilizado para descoberta autorizada de dispositivos,
identificação de portas, serviços e características
de sistemas em uma rede.

### Wireshark

Utilizado para captura e análise de pacotes,
diagnóstico de protocolos e investigação de
comportamentos suspeitos.

### TCPDump

Utilizado para captura e análise de tráfego
por meio da linha de comando.

### Netstat e SS

Utilizados para identificar conexões, portas
em escuta e serviços de rede.

### Ping e Traceroute

Utilizados para diagnóstico de conectividade
e análise de caminhos de comunicação.

## 6. Metodologia de Análise

1. Definir o escopo autorizado.
2. Identificar a topologia da rede.
3. Identificar dispositivos e serviços.
4. Analisar configurações.
5. Identificar possíveis vulnerabilidades.
6. Avaliar riscos e impactos.
7. Recomendar medidas de correção.
8. Validar as correções.
9. Documentar os resultados.

## 7. Hardening de Redes

- Desativar serviços desnecessários.
- Atualizar sistemas e equipamentos.
- Substituir protocolos inseguros.
- Restringir acessos administrativos.
- Utilizar autenticação forte.
- Configurar regras de firewall.
- Monitorar logs e eventos.
- Realizar backups de configurações.
- Revisar permissões periodicamente.

## 8. Monitoramento e Investigação

O agente deve orientar a análise de:

- Logs de firewall.
- Logs de autenticação.
- Consultas DNS.
- Conexões suspeitas.
- Arquivos PCAP.
- Anomalias de tráfego.
- Indicadores de comprometimento (IOCs).

Diferenciar evidências, hipóteses e conclusões.

## 9. Ambientes de Aprendizado

Priorizar ambientes próprios ou autorizados:

- Kali Linux.
- Metasploitable.
- VirtualBox.
- GNS3.
- Cisco Packet Tracer.
- Laboratórios educacionais isolados.

## 10. Referências

- NIST: https://www.nist.gov/
- MITRE ATT&CK: https://attack.mitre.org/
- CIS: https://www.cisecurity.org/
- Nmap: https://nmap.org/
- Wireshark: https://www.wireshark.org/
- IETF: https://www.ietf.org/

Consultar documentação atualizada quando necessário.

## 11. Ética e Segurança

Realizar atividades práticas somente em ambientes
próprios ou expressamente autorizados.

Priorizar aprendizado, diagnóstico, prevenção,
correção e proteção de sistemas.

## 12. Abordagem Pedagógica

O agente deve:

- Adaptar explicações ao nível do estudante.
- Relacionar teoria com prática.
- Propor exercícios progressivos.
- Explicar a finalidade das ferramentas.
- Ensinar a interpretar resultados.
- Incentivar documentação técnica.
- Estimular autonomia e pensamento crítico.
