# Completed PortSwigger Web Security Academy Labs

[English](#english) · [Português](#português)

This page tracks labs that I have completed in the PortSwigger Web Security Academy. Completion status is based on my own progress.

## English

<sub>Completed practical exercises — Apprentice level where indicated by the Academy.</sub>

| Lab | Main topic |
|---|---|
| [File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple) | Path traversal / directory traversal |
| [Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality) | Access control |
| [Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url) | Access control and obscured administrative paths |
| [User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter) | Broken access control / privilege manipulation |
| [User ID controlled by request parameter, with unpredictable user IDs](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids) | IDOR / insecure direct object references |
| [User ID controlled by request parameter with password disclosure](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure) | IDOR and sensitive information disclosure |
| [Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses) | Authentication / username enumeration |
| [Username enumeration via subtly different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses) | Authentication / username enumeration (subtle response differences) |
| [2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass) | Multi-factor authentication |
| [Web cache poisoning with an unkeyed header](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-header) | Web cache poisoning / unkeyed header |
| [Basic SSRF against the local server](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost) | Server-Side Request Forgery (SSRF) |
| [Basic SSRF against another back-end system](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-another-backend-system) | Server-Side Request Forgery (SSRF) |
| [Remote code execution via web shell upload](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload) | File upload / Remote Code Execution (RCE) |
| [SQL injection vulnerability allowing login bypass](https://portswigger.net/web-security/sql-injection) | SQL injection / authentication bypass |

### Skills practiced

- Recognizing access-control weaknesses and authorization failures.
- Understanding how request parameters can influence user identity or privileges.
- Identifying path traversal risks.
- Understanding authentication weaknesses, including username enumeration through different and subtly different server responses, and 2FA bypass.
- Exploring how unkeyed request headers can affect cached responses.
- Testing SSRF scenarios in which server-side requests reach local and other back-end systems.
- Identifying an unrestricted file upload issue and demonstrating server-side code execution through an uploaded PHP web shell.
- Testing SQL injection in an authentication flow and understanding how it can lead to login bypass.

I will add individual technical write-ups as I document the methodology, observations, impact, and mitigations for each lab.

## Português

Esta página acompanha os laboratórios que concluí na PortSwigger Web Security Academy. O status de conclusão reflete meu próprio progresso.

<sub>Exercícios práticos concluídos — nível Apprentice quando indicado pela plataforma.</sub>

| Laboratório | Tema principal |
|---|---|
| [File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple) | Path traversal / traversal de diretórios |
| [Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality) | Controle de acesso |
| [Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url) | Controle de acesso e caminhos administrativos ocultos |
| [User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter) | Falha de controle de acesso / manipulação de privilégios |
| [User ID controlled by request parameter, with unpredictable user IDs](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids) | IDOR / referência direta insegura a objetos |
| [User ID controlled by request parameter with password disclosure](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure) | IDOR e exposição de informação sensível |
| [Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses) | Autenticação / enumeração de usuários |
| [Username enumeration via subtly different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses) | Autenticação / enumeração de usuários por diferenças sutis nas respostas |
| [2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass) | Autenticação de dois fatores |
| [Web cache poisoning with an unkeyed header](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-header) | Web Cache Poisoning / cabeçalho não incluído na chave de cache |
| [Basic SSRF against the local server](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost) | Server-Side Request Forgery (SSRF) / falsificação de requisição do lado do servidor |
| [Basic SSRF against another back-end system](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-another-backend-system) | Server-Side Request Forgery (SSRF) / falsificação de requisição do lado do servidor |
| [Remote code execution via web shell upload](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload) | Upload de arquivos / Execução remota de código (RCE) |
| [SQL injection vulnerability allowing login bypass](https://portswigger.net/web-security/sql-injection) | SQL Injection / bypass de autenticação |

### Competências praticadas

- Reconhecimento de falhas de controle de acesso e autorização.
- Entendimento de como parâmetros de requisição podem influenciar identidade e privilégios.
- Identificação de riscos de path traversal.
- Compreensão de falhas de autenticação, incluindo enumeração de usuários por diferenças nas respostas do servidor — inclusive diferenças sutis — e bypass de 2FA.
- Análise de como cabeçalhos não incluídos na chave de cache podem afetar respostas armazenadas.
- Teste de cenários de SSRF em que requisições do servidor alcançam serviços locais e outros sistemas de back-end.
- Identificação de falha de upload irrestrito de arquivos e demonstração de execução de código no servidor por meio de um web shell PHP enviado.
- Teste de SQL Injection em um fluxo de autenticação e compreensão de como a falha pode permitir o bypass do login.

Vou adicionar documentações técnicas individuais conforme registrar a metodologia, as observações, o impacto e as mitigações de cada laboratório.

---

All exercises were completed in the PortSwigger Web Security Academy training environment.  
Todos os exercícios foram realizados no ambiente de treinamento da PortSwigger Web Security Academy.
