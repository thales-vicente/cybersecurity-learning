# User ID Controlled by Request Parameter, with Unpredictable User IDs

> **Platform:** PortSwigger Web Security Academy  
> **Category:** Access Control  
> **Difficulty:** Apprentice  
> **Status:** Solved  
> **Tools:** Burp Suite — Proxy and Repeater

## 🇬🇧 English

### Overview
This lab demonstrates an insecure direct object reference (IDOR) / broken object-level authorization issue. The application uses a user identifier supplied in a request to select which user's information to return. Even when identifiers are difficult to guess, the server must verify that the authenticated user is authorized to access the requested account.

### Practical workflow
1. Used Burp Proxy to intercept and inspect the request that retrieved user-specific information.
2. Identified the user ID parameter in the request.
3. Used Burp Repeater to change the identifier to another user ID and resend the request.
4. Observed that the application returned information belonging to another user without the required authorization check.
5. Completed the lab and confirmed the **Solved** status.

### Security impact
An IDOR can expose another user's private information or allow unauthorized actions on their behalf. Unpredictable identifiers can make enumeration harder, but they do not replace object-level authorization checks.

### Mitigations
- Enforce server-side authorization for every object access, verifying that the current user may access the specific record.
- Scope database queries to the authenticated user's permissions wherever possible.
- Do not rely on unpredictable IDs or UUIDs as an authorization mechanism.
- Apply least privilege and avoid exposing unnecessary personal data.
- Test direct object references across users and roles.

### References
- [PortSwigger — Insecure direct object references (IDOR)](https://portswigger.net/web-security/access-control/idor)
- [PortSwigger lab — User ID controlled by request parameter, with unpredictable user IDs](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)

---

## 🇧🇷 Português

### Visão geral
Este laboratório demonstra uma falha de referência direta insegura a objetos (**IDOR**) / falha de autorização em nível de objeto. A aplicação utiliza um identificador de usuário enviado na requisição para selecionar quais informações retornar. Mesmo quando os identificadores são difíceis de adivinhar, o servidor precisa verificar se o usuário autenticado tem autorização para acessar a conta solicitada.

### Metodologia prática
1. Utilizei o Burp Proxy para interceptar e inspecionar a requisição que recuperava informações específicas de um usuário.
2. Identifiquei o parâmetro que continha o ID do usuário.
3. Utilizei o Burp Repeater para alterar o identificador para o de outro usuário e reenviar a requisição.
4. Observei que a aplicação retornou informações pertencentes a outro usuário sem a verificação de autorização necessária.
5. Concluí o laboratório e confirmei o status **Solved**.

### Impacto de segurança
Uma falha IDOR pode expor informações privadas de outros usuários ou permitir ações não autorizadas em nome deles. Identificadores imprevisíveis podem dificultar a enumeração, mas não substituem verificações de autorização em nível de objeto.

### Medidas de mitigação
- Aplicar autorização no servidor para cada acesso a objeto, verificando se o usuário atual pode acessar aquele registro específico.
- Restringir consultas ao banco de dados conforme as permissões do usuário autenticado sempre que possível.
- Não depender de IDs imprevisíveis ou UUIDs como mecanismo de autorização.
- Aplicar o princípio do menor privilégio e evitar expor dados pessoais desnecessários.
- Testar referências diretas a objetos entre diferentes usuários e funções.

### Referências
- [PortSwigger — Insecure direct object references (IDOR)](https://portswigger.net/web-security/access-control/idor)
- [Laboratório — User ID controlled by request parameter, with unpredictable user IDs](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)

---

*This write-up documents a completed training exercise in the PortSwigger Web Security Academy. It is not a professional penetration test or an assessment of a real-world target.*

*Este documento registra um exercício concluído no ambiente de treinamento da PortSwigger Web Security Academy. Não representa um teste de invasão profissional nem uma avaliação de um alvo real.*
