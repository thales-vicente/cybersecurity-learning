# Unprotected Admin Functionality

> **Platform:** PortSwigger Web Security Academy  
> **Category:** Access Control  
> **Difficulty:** Apprentice  
> **Status:** Solved  
> **Tools:** Burp Suite — Proxy and Repeater

## 🇬🇧 English

### Overview
This lab demonstrates broken access control: an administrative interface is exposed without adequate authorization checks. The application's `robots.txt` file discloses the administrative path. The presence of a path in `robots.txt` is not an access-control mechanism; it is merely a hint for crawlers and can also reveal interesting application paths.

### Practical workflow
1. Inspected the application's publicly accessible `/robots.txt` file.
2. Identified the administrative path disclosed there.
3. Accessed the administrative functionality without the required authorization.
4. Used Burp Suite to inspect HTTP requests and responses; Proxy was used to intercept traffic and Repeater to resend requests during testing.
5. Completed the lab and confirmed the **Solved** status.

### Security impact
If administrative functionality is available without proper server-side authorization, an unauthenticated or low-privileged user may perform actions intended only for administrators. Depending on the functionality exposed, this can lead to unauthorized changes, account compromise, or broader application compromise.

### Mitigations
- Enforce authorization checks on the server for every administrative route and action.
- Deny access by default and grant privileges explicitly according to the authenticated user's role.
- Do not rely on hidden URLs, `robots.txt`, client-side controls, or obscurity as security boundaries.
- Apply least privilege and log security-sensitive administrative actions.
- Test access control for both direct page requests and underlying action endpoints.

### References
- [PortSwigger — Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [PortSwigger lab — Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)

---

## 🇧🇷 Português

### Visão geral
Este laboratório demonstra uma falha de controle de acesso: uma interface administrativa fica exposta sem verificações adequadas de autorização. O arquivo público `robots.txt` da aplicação revela o caminho administrativo. A presença de um caminho nesse arquivo não é um mecanismo de controle de acesso; ele é uma orientação para rastreadores e também pode acabar revelando caminhos interessantes da aplicação.

### Metodologia prática
1. Inspecionei o arquivo `/robots.txt`, disponível publicamente na aplicação.
2. Identifiquei o caminho administrativo divulgado no arquivo.
3. Acessei a funcionalidade administrativa sem a autorização necessária.
4. Utilizei o Burp Suite para inspecionar requisições e respostas HTTP: o Proxy para interceptar o tráfego e o Repeater para reenviar requisições durante os testes.
5. Concluí o laboratório e confirmei o status **Solved**.

### Impacto de segurança
Quando funcionalidades administrativas não possuem autorização adequada no servidor, usuários não autenticados ou com poucos privilégios podem executar ações destinadas apenas a administradores. Dependendo das funcionalidades expostas, isso pode permitir alterações não autorizadas, comprometimento de contas ou impactos mais amplos na aplicação.

### Medidas de mitigação
- Implementar verificações de autorização no servidor para cada rota e ação administrativa.
- Negar acesso por padrão e conceder privilégios explicitamente conforme a função do usuário autenticado.
- Não depender de URLs ocultas, `robots.txt`, controles no lado do cliente ou obscuridade como barreiras de segurança.
- Aplicar o princípio do menor privilégio e registrar ações administrativas sensíveis.
- Testar o controle de acesso tanto nas páginas quanto nos endpoints que executam as ações.

### Referências
- [PortSwigger — Vulnerabilidades de controle de acesso](https://portswigger.net/web-security/access-control)
- [Laboratório — Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)

---

*This write-up documents a completed training exercise in the PortSwigger Web Security Academy. It is not a professional penetration test or an assessment of a real-world target.*

*Este documento registra um exercício concluído no ambiente de treinamento da PortSwigger Web Security Academy. Não representa um teste de invasão profissional nem uma avaliação de um alvo real.*
