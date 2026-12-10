# User ID Controlled by Request Parameter with Password Disclosure

> **Platform:** PortSwigger Web Security Academy  
> **Category:** Access Control  
> **Difficulty:** Apprentice  
> **Status:** Solved  
> **Tools:** Burp Suite — Proxy and Repeater

## 🇬🇧 English

### Overview
This lab demonstrates broken access control through a user-controlled identifier in a request. By manipulating the identifier, it is possible to access another user's account information. In this lab, the exposed information includes a password, illustrating how an authorization flaw can become a sensitive information disclosure issue.

### Practical workflow
1. Used Burp Proxy to intercept and inspect the request for user-specific account information.
2. Identified the request parameter that selected the user record.
3. Used Burp Repeater to modify the identifier and resend the request.
4. Observed that the response disclosed another user's information, including a password.
5. Completed the lab and confirmed the **Solved** status.

### Security impact
Unauthorized disclosure of passwords can enable account takeover, especially if credentials are reused across services. Even when a password is not directly disclosed, exposing credential-related information can significantly increase the risk of further compromise.

### Mitigations
- Enforce server-side, object-level authorization for every user record and sensitive field.
- Return only the information required for the current operation; never include plaintext passwords in responses.
- Store passwords using a strong, adaptive password-hashing algorithm with unique salts.
- Avoid relying on user-controlled identifiers as proof of authorization.
- Add access-control tests that attempt to retrieve other users' records and sensitive attributes.

### References
- [PortSwigger — Insecure direct object references (IDOR)](https://portswigger.net/web-security/access-control/idor)
- [PortSwigger lab — User ID controlled by request parameter with password disclosure](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure)

---

## 🇧🇷 Português

### Visão geral
Este laboratório demonstra uma falha de controle de acesso causada por um identificador de usuário controlável na requisição. Ao manipular esse identificador, é possível acessar informações da conta de outro usuário. Neste exercício, os dados expostos incluem uma senha, mostrando como uma falha de autorização pode resultar em divulgação de informações sensíveis.

### Metodologia prática
1. Utilizei o Burp Proxy para interceptar e inspecionar a requisição de informações específicas de uma conta.
2. Identifiquei o parâmetro da requisição que selecionava o registro do usuário.
3. Utilizei o Burp Repeater para modificar o identificador e reenviar a requisição.
4. Observei que a resposta expôs informações de outro usuário, incluindo uma senha.
5. Concluí o laboratório e confirmei o status **Solved**.

### Impacto de segurança
A divulgação não autorizada de senhas pode permitir a tomada de contas, especialmente quando as credenciais são reutilizadas em outros serviços. Mesmo quando uma senha não é exposta diretamente, a divulgação de informações relacionadas a credenciais pode aumentar significativamente o risco de comprometimento.

### Medidas de mitigação
- Implementar autorização em nível de objeto no servidor para cada registro de usuário e campo sensível.
- Retornar somente as informações necessárias para a operação; nunca incluir senhas em texto puro nas respostas.
- Armazenar senhas usando algoritmos adaptativos e robustos de hash, com salts únicos.
- Não utilizar identificadores controlados pelo usuário como prova de autorização.
- Criar testes de controle de acesso que tentem recuperar registros e atributos sensíveis de outros usuários.

### Referências
- [PortSwigger — Insecure direct object references (IDOR)](https://portswigger.net/web-security/access-control/idor)
- [Laboratório — User ID controlled by request parameter with password disclosure](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure)

---

*This write-up documents a completed training exercise in the PortSwigger Web Security Academy. It is not a professional penetration test or an assessment of a real-world target.*

*Este documento registra um exercício concluído no ambiente de treinamento da PortSwigger Web Security Academy. Não representa um teste de invasão profissional nem uma avaliação de um alvo real.*
