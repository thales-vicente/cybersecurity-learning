# Unprotected Admin Functionality with Unpredictable URL

> **Platform:** PortSwigger Web Security Academy  
> **Category:** Access Control  
> **Difficulty:** Apprentice  
> **Status:** Solved  
> **Tools:** Browser source-code inspection, Burp Suite — Proxy and Repeater

## 🇬🇧 English

### Overview
This lab demonstrates that an administrative interface can remain unprotected even when its URL is difficult to guess. The administrative path is disclosed in the application's client-side source code. An unpredictable URL is not a substitute for server-side authentication and authorization.

### Practical workflow
1. Inspected the application's page source and found the administrative path exposed in the code.
2. Navigated to the discovered path.
3. Tested the administrative functionality and observed that access was not properly restricted.
4. Used Burp Suite to inspect HTTP traffic with Proxy and to resend requests with Repeater.
5. Completed the lab and confirmed the **Solved** status.

### Security impact
Relying on a secret or hard-to-guess URL can expose administrative functionality if the path is disclosed through source code, logs, browser history, referrals, or other information leaks. Without server-side authorization, users who discover the URL may gain access to privileged actions.

### Mitigations
- Enforce authentication and server-side authorization for every administrative route and action.
- Check permissions on each request; do not rely on the URL being difficult to discover.
- Apply deny-by-default access control and least privilege.
- Avoid exposing sensitive routes unnecessarily in client-side code, while recognizing that hiding a path is not a security control.
- Log and monitor access to administrative functionality.

### References
- [PortSwigger — Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [PortSwigger lab — Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)

---

## 🇧🇷 Português

### Visão geral
Este laboratório demonstra que uma interface administrativa pode continuar desprotegida mesmo quando seu endereço é difícil de adivinhar. O caminho administrativo é revelado no código-fonte do lado do cliente. Uma URL imprevisível não substitui mecanismos de autenticação e autorização no servidor.

### Metodologia prática
1. Analisei o código-fonte da página da aplicação e encontrei o caminho administrativo exposto no código.
2. Acessei o caminho identificado.
3. Testei a funcionalidade administrativa e observei que o acesso não estava devidamente restrito.
4. Utilizei o Burp Suite para inspecionar o tráfego HTTP com o Proxy e reenviar requisições com o Repeater.
5. Concluí o laboratório e confirmei o status **Solved**.

### Impacto de segurança
Confiar em uma URL secreta ou difícil de adivinhar pode expor funcionalidades administrativas caso o caminho seja revelado no código-fonte, em logs, no histórico do navegador, em informações de referência ou por outros vazamentos. Sem autorização no servidor, usuários que descobrirem o endereço podem obter acesso a ações privilegiadas.

### Medidas de mitigação
- Exigir autenticação e autorização no servidor para cada rota e ação administrativa.
- Verificar as permissões em cada requisição; não depender de um endereço difícil de descobrir.
- Adotar bloqueio por padrão e o princípio do menor privilégio.
- Evitar expor rotas sensíveis desnecessariamente no código do cliente, lembrando que ocultar um caminho não é um controle de segurança.
- Registrar e monitorar o acesso às funcionalidades administrativas.

### Referências
- [PortSwigger — Vulnerabilidades de controle de acesso](https://portswigger.net/web-security/access-control)
- [Laboratório — Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)

---

*This write-up documents a completed training exercise in the PortSwigger Web Security Academy. It is not a professional penetration test or an assessment of a real-world target.*

*Este documento registra um exercício concluído no ambiente de treinamento da PortSwigger Web Security Academy. Não representa um teste de invasão profissional nem uma avaliação de um alvo real.*
