# User Role Controlled by Request Parameter

> **Platform:** PortSwigger Web Security Academy  
> **Category:** Access Control  
> **Difficulty:** Apprentice  
> **Status:** Solved  
> **Tools:** Burp Suite — Proxy and Repeater

## 🇬🇧 English

### Overview
This lab demonstrates broken access control caused by trusting a client-controllable request parameter to determine a user's role. When the server accepts a role value supplied or modified by the client without independently verifying the user's permissions, a user may be able to obtain privileges they should not have.

### Practical workflow
1. Used Burp Proxy to intercept and inspect the application's HTTP requests.
2. Identified a request parameter that influenced the user's role.
3. Used Burp Repeater to modify the parameter and resend the request.
4. Observed how the application handled the altered role value and completed the lab.
5. Confirmed the **Solved** status in the PortSwigger Web Security Academy.

### Security impact
If authorization decisions rely on client-controlled role information, a lower-privileged user may escalate privileges and access functionality intended for administrators or other privileged users. The impact depends on the actions exposed to the elevated role.

### Mitigations
- Determine roles and permissions from trusted server-side session data, not values supplied by the client.
- Enforce authorization checks on every sensitive request and action.
- Apply deny-by-default access control and least privilege.
- Do not treat hidden fields, cookies, or request parameters as trustworthy authorization evidence.
- Add tests that attempt to modify role-related values and access privileged endpoints.

### References
- [PortSwigger — Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [PortSwigger lab — User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)

---

## 🇧🇷 Português

### Visão geral
Este laboratório demonstra uma falha de controle de acesso causada pela confiança em um parâmetro da requisição, controlável pelo cliente, para determinar a função de um usuário. Quando o servidor aceita um valor de função enviado ou alterado pelo cliente sem verificar independentemente suas permissões, o usuário pode conseguir privilégios que não deveria possuir.

### Metodologia prática
1. Utilizei o Burp Proxy para interceptar e inspecionar as requisições HTTP da aplicação.
2. Identifiquei um parâmetro da requisição que influenciava a função do usuário.
3. Utilizei o Burp Repeater para modificar o parâmetro e reenviar a requisição.
4. Observei como a aplicação tratava o valor de função alterado e concluí o laboratório.
5. Confirmei o status **Solved** na PortSwigger Web Security Academy.

### Impacto de segurança
Quando decisões de autorização dependem de informações de função controladas pelo cliente, um usuário com poucos privilégios pode conseguir escalonar seus privilégios e acessar funcionalidades destinadas a administradores ou outros usuários privilegiados. O impacto depende das ações disponíveis para a função obtida.

### Medidas de mitigação
- Determinar funções e permissões com base em dados confiáveis mantidos no servidor, e não em valores fornecidos pelo cliente.
- Aplicar verificações de autorização em cada requisição e ação sensível.
- Adotar bloqueio por padrão e o princípio do menor privilégio.
- Não tratar campos ocultos, cookies ou parâmetros de requisição como evidências confiáveis de autorização.
- Criar testes que tentem modificar valores relacionados a funções e acessar endpoints privilegiados.

### Referências
- [PortSwigger — Vulnerabilidades de controle de acesso](https://portswigger.net/web-security/access-control)
- [Laboratório — User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)

---

*This write-up documents a completed training exercise in the PortSwigger Web Security Academy. It is not a professional penetration test or an assessment of a real-world target.*

*Este documento registra um exercício concluído no ambiente de treinamento da PortSwigger Web Security Academy. Não representa um teste de invasão profissional nem uma avaliação de um alvo real.*
