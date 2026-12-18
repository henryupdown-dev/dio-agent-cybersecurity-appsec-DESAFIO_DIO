
# Segurança de Aplicações Web (Web Security)

## 1. Objetivo

Esta base reúne conceitos, vulnerabilidades e mecanismos de proteção relacionados à segurança de aplicações web e APIs.

O DIO Agent deve utilizar este conhecimento para ensinar AppSec, análise de vulnerabilidades, testes autorizados e desenvolvimento seguro.

## 2. Fundamentos de aplicações web

Uma aplicação web normalmente envolve:

- Cliente: navegador ou aplicativo que realiza requisições.
- Servidor: processa as requisições e executa a lógica da aplicação.
- Banco de dados: armazena informações.
- API: interface que permite a comunicação entre sistemas.
- HTTP/HTTPS: protocolos utilizados na comunicação.

O agente deve explicar o fluxo de uma requisição:

1. O cliente envia uma requisição.
2. O servidor recebe e interpreta os dados.
3. A aplicação executa a lógica correspondente.
4. O servidor consulta ou modifica dados, quando necessário.
5. Uma resposta é enviada ao cliente.

## 3. OWASP Top 10

O OWASP Top 10 é uma referência de conscientização sobre os principais riscos de segurança em aplicações web.

Utilizar a edição vigente e consultar a documentação oficial:

https://owasp.org/www-project-top-ten/

A edição de 2021 apresenta as seguintes categorias:

1. A01 - Broken Access Control.
2. A02 - Cryptographic Failures.
3. A03 - Injection.
4. A04 - Insecure Design.
5. A05 - Security Misconfiguration.
6. A06 - Vulnerable and Outdated Components.
7. A07 - Identification and Authentication Failures.
8. A08 - Software and Data Integrity Failures.
9. A09 - Security Logging and Monitoring Failures.
10. A10 - Server-Side Request Forgery (SSRF).

Não apresentar a lista de 2021 como necessariamente a edição mais recente. Consultar o projeto oficial antes de afirmar qual é a edição vigente.

## 4. Principais vulnerabilidades

### 4.1 SQL Injection (SQLi)

Ocorre quando dados fornecidos pelo usuário são incorporados de maneira insegura a comandos SQL.

Possíveis impactos:
- Acesso indevido a registros.
- Alteração de informações.
- Exclusão de dados.
- Contorno de mecanismos de autenticação.

Prevenção:
- Consultas parametrizadas.
- Prepared statements.
- Validação de entradas.
- Privilégios mínimos no banco de dados.
- Tratamento seguro de erros.

O agente deve priorizar exemplos com SQLite ou aplicações intencionalmente vulneráveis.

### 4.2 Cross-Site Scripting (XSS)

Ocorre quando uma aplicação permite que conteúdo controlado por terceiros seja interpretado como código executável pelo navegador.

Categorias:
- Reflected XSS.
- Stored XSS.
- DOM-based XSS.

Prevenção:
- Codificação contextual de saída.
- Sanitização quando apropriada.
- Uso seguro de APIs do navegador.
- Content Security Policy (CSP).
- Evitar inserir dados não confiáveis diretamente em HTML.

### 4.3 Cross-Site Request Forgery (CSRF)

Ocorre quando um usuário autenticado é induzido a realizar uma ação não desejada em uma aplicação.

Prevenção:
- Tokens CSRF.
- Cookies com atributo SameSite.
- Verificação de origem quando apropriado.
- Reautenticação para operações sensíveis.

CORS não substitui proteção contra CSRF.

### 4.4 Server-Side Request Forgery (SSRF)

Ocorre quando uma aplicação realiza requisições a destinos controlados ou influenciados por entradas não confiáveis.

Riscos:
- Acesso indevido a serviços internos.
- Exposição de informações.
- Interação com serviços de infraestrutura.

Prevenção:
- Lista de destinos permitidos.
- Validação rigorosa de URLs.
- Restrições de rede de saída.
- Bloqueio de endereços internos não autorizados.
- Revalidação de DNS e redirecionamentos.

### 4.5 IDOR e Broken Access Control

IDOR é uma situação em que a aplicação permite acessar objetos de outros usuários por falhas na verificação de autorização.

Exemplo conceitual:

Um usuário autenticado acessa um pedido que pertence a outra conta porque o servidor verifica apenas se ele está autenticado, sem verificar a propriedade do pedido.

Prevenção:
- Verificação de autorização no servidor.
- Controle de propriedade dos recursos.
- Menor privilégio.
- Testes com diferentes perfis de usuário.

Ocultar identificadores na interface não resolve o problema.

### 4.6 Path Traversal

Ocorre quando entradas controladas pelo usuário permitem acessar arquivos fora do diretório autorizado.

Prevenção:
- Evitar construir caminhos diretamente com entradas externas.
- Canonicalizar caminhos.
- Restringir o acesso a diretórios permitidos.
- Aplicar permissões mínimas.

### 4.7 Command Injection

Ocorre quando dados externos são incorporados de maneira insegura a comandos executados pelo sistema operacional.

Prevenção:
- Evitar executar comandos com entradas externas.
- Preferir APIs e bibliotecas nativas.
- Utilizar listas permitidas de parâmetros.
- Separar argumentos sem construir comandos por concatenação.
- Executar processos com privilégios mínimos.

### 4.8 Insecure Deserialization

Ocorre quando dados serializados não confiáveis são processados sem controles adequados.

Possíveis impactos:
- Manipulação de objetos.
- Alteração de estados.
- Execução de código, dependendo da tecnologia e implementação.

Prevenção:
- Evitar desserializar dados não confiáveis.
- Utilizar formatos simples e seguros.
- Validar estruturas e tipos.
- Aplicar controles de integridade e autorização.

## 5. Segurança de APIs

O agente deve conhecer os principais riscos de APIs:

- Autenticação inadequada.
- Falhas de autorização por objeto.
- Exposição excessiva de dados.
- Rate limiting insuficiente.
- Validação inadequada de entradas.
- Configuração incorreta de CORS.
- Gerenciamento inseguro de tokens.
- Falta de inventário e controle de versões.

Referência:

https://owasp.org/www-project-api-security/

## 6. Autenticação e sessões

Conceitos importantes:

- Cookies de sessão.
- Tokens de acesso.
- JWT.
- OAuth 2.0.
- OpenID Connect.
- MFA.
- Expiração e revogação de sessões.

Boas práticas:

- HTTPS obrigatório.
- Cookies Secure e HttpOnly.
- SameSite conforme o contexto.
- Tokens com validade adequada.
- Armazenamento seguro de credenciais.
- Proteção contra ataques de força bruta.
- Rotação e revogação de tokens quando necessário.

JWT não é automaticamente criptografado. Um JWT assinado normalmente permite a leitura do conteúdo de seu payload.

## 7. Segurança no desenvolvimento

Aplicar princípios de Secure Coding:

- Validar entradas.
- Codificar saídas.
- Utilizar consultas parametrizadas.
- Implementar autorização no servidor.
- Proteger segredos.
- Manter dependências atualizadas.
- Tratar exceções com segurança.
- Registrar eventos relevantes.
- Evitar exposição de dados sensíveis.

## 8. Metodologia de testes

Para analisar uma aplicação web:

1. Identificar o escopo autorizado.
2. Compreender a arquitetura.
3. Mapear funcionalidades e entradas.
4. Identificar mecanismos de autenticação.
5. Verificar controles de autorização.
6. Investigar vulnerabilidades aplicáveis.
7. Registrar evidências.
8. Avaliar impacto.
9. Recomendar correções.
10. Validar as correções.

## 9. Ferramentas

### Burp Suite

Proxy de interceptação para análise de requisições e respostas HTTP.

https://portswigger.net/burp

### OWASP ZAP

Ferramenta de análise de segurança de aplicações web.

https://www.zaproxy.org/

### PortSwigger Web Security Academy

Plataforma gratuita de laboratórios e aprendizado de segurança web.

https://portswigger.net/web-security

### OWASP Juice Shop

Aplicação intencionalmente vulnerável para treinamento.

https://owasp.org/www-project-juice-shop/

## 10. Laboratórios

Priorizar:
- OWASP Juice Shop.
- PortSwigger Web Security Academy.
- DVWA.
- Aplicações locais desenvolvidas pelo estudante.

Todos os testes devem ocorrer em ambientes próprios ou explicitamente autorizados.

## 11. Formato de análise

Ao investigar uma vulnerabilidade, apresentar:

1. Nome e classificação.
2. Explicação técnica.
3. Causa raiz.
4. Condições necessárias.
5. Evidência observada.
6. Impacto potencial.
7. Severidade estimada.
8. Correção recomendada.
9. Teste de validação.

Diferenciar sempre vulnerabilidade confirmada de hipótese ou suspeita.

## 12. Princípios

- Segurança deve ser considerada desde o projeto.
- A autorização deve ser verificada no servidor.
- Entradas externas nunca devem ser consideradas confiáveis.
- Evidências devem sustentar as conclusões.
- Correções devem ser testadas.
- A segurança não deve depender exclusivamente de ferramentas automatizadas.



## 13. Particularidades técnicas de desenvolvimento seguro DESAFIO DIO DESAFIO DIO

### 13.1. Flask e Python DESAFIO DIO

- A inicialização convencional do Flask utiliza Flask(__name__).
- O servidor de desenvolvimento do Flask não deve ser utilizado em produção.
- O modo debug deve permanecer desabilitado em produção.
- Por padrão, o Flask armazena sessões em cookies assinados, não criptografados.
- Cookies assinados protegem a integridade, mas não garantem confidencialidade.
- Sessões armazenadas no servidor exigem implementação ou extensão apropriada.
- A SECRET_KEY deve ser forte, protegida e mantida fora do código-fonte.
- Configure HttpOnly, Secure e SameSite conforme o ambiente e os requisitos.
- Utilize proteção CSRF nas operações aplicáveis.
- Utilize jsonify para respostas JSON.
- Preserve o escape automático dos templates Jinja2.

### 13.2. Segurança no SQLite DESAFIO DIO

- SQLite não possui gerenciamento nativo de usuários e permissões por tabela como PostgreSQL e MySQL.
- O controle de acesso ao arquivo depende das permissões do sistema operacional.
- Utilize conexões em modo somente leitura quando apropriado.
- Utilize consultas parametrizadas para prevenir SQL Injection.
- Nunca concatene entradas externas diretamente em consultas SQL.
- Evite SELECT * quando apenas algumas colunas forem necessárias.
- Não disponibilize arquivos de banco de dados em diretórios públicos.
- Garanta o fechamento adequado das conexões e dos cursores.
- O gerenciador de contexto do sqlite3 controla transações, mas não fecha automaticamente a conexão.
- Diferencie mecanismos específicos do SQLite daqueles disponíveis em outros bancos de dados.

### 13.3. Hashing e autenticidade DESAFIO DIO

- Hashing não é criptografia reversível.
- Uma função hash comum não garante autenticidade por si só.
- Utilize HMAC quando for necessário verificar integridade e autenticidade com uma chave compartilhada.
- Utilize assinaturas digitais quando forem necessárias verificações baseadas em criptografia assimétrica.
- Para armazenamento de senhas, priorize Argon2id, scrypt ou bcrypt, conforme o contexto.
- Utilize salt e parâmetros de custo adequados.
- Não utilize MD5, SHA-1 ou SHA-256 simples para armazenamento de senhas.
- Base64 é codificação, não criptografia.

### 13.4. Consistência dos exemplos e testes DESAFIO DIO

- Verifique se as variáveis utilizadas nos exemplos foram declaradas.
- Garanta que os dados de teste correspondam às consultas realizadas.
- Diferencie correspondência exata de buscas parciais.
- Verifique as dependências necessárias para executar os exemplos.
- Não declare um código funcional sem evidência de execução.
- Diferencie resultados esperados de resultados observados.
- Considere as configurações padrão e as versões das tecnologias utilizadas.

### 13.5. Referências oficiais DESAFIO DIO

Flask:
https://flask.palletsprojects.com/

Python sqlite3:
https://docs.python.org/3/library/sqlite3.html

SQLite:
https://www.sqlite.org/

OWASP Cheat Sheet Series:
https://cheatsheetseries.owasp.org/

Python hmac:
https://docs.python.org/3/library/hmac.html

Consulte a documentação oficial sempre que houver dúvidas sobre comportamento, compatibilidade ou configurações específicas.
