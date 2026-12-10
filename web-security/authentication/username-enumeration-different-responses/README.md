# Username Enumeration via Different Responses

> **Platform:** PortSwigger Web Security Academy  
> **Category:** Authentication  
> **Difficulty:** Apprentice  
> **Status:** Solved  
> **Tools:** Burp Suite — Proxy and Repeater

## 🇬🇧 English

### Overview
This lab demonstrates username enumeration through differences in server responses during login attempts. If an application responds differently when a username exists versus when it does not, an attacker may be able to identify valid usernames.

### Practical workflow
1. Used Burp Proxy to intercept and inspect authentication requests and responses.
2. Compared server responses for login attempts using different candidate usernames.
3. Used Burp Repeater to resend requests and compare response behavior.
4. Identified a valid username based on the response differences and completed the lab.
5. Confirmed the **Solved** status in the PortSwigger Web Security Academy.

### Security impact
Username enumeration can help attackers build a list of valid accounts, making targeted password attacks, credential stuffing, and phishing more effective. The risk increases when combined with weak passwords or insufficient login protections.

### Mitigations
- Use consistent, generic authentication error messages for invalid usernames and passwords.
- Avoid response differences that reveal account existence through status codes, response bodies, or redirects.
- Apply rate limiting and monitoring to suspicious authentication attempts.
- Use multi-factor authentication and breached-password protections.
- Ensure timing differences do not provide a practical account-enumeration signal.

### References
- [PortSwigger — Username enumeration](https://portswigger.net/web-security/authentication/password-based#username-enumeration)
- [PortSwigger lab — Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

---

## 🇧🇷 Português

### Visão geral
Este laboratório demonstra a enumeração de usuários por meio de diferenças nas respostas do servidor durante tentativas de login. Se uma aplicação responder de maneira diferente quando um nome de usuário existe e quando não existe, um atacante poderá identificar contas válidas.

### Metodologia prática
1. Utilizei o Burp Proxy para interceptar e inspecionar requisições e respostas de autenticação.
2. Comparei as respostas do servidor para tentativas de login com diferentes nomes de usuário candidatos.
3. Utilizei o Burp Repeater para reenviar requisições e comparar o comportamento das respostas.
4. Identifiquei um nome de usuário válido com base nas diferenças de resposta e concluí o laboratório.
5. Confirmei o status **Solved** na PortSwigger Web Security Academy.

### Impacto de segurança
A enumeração de usuários pode ajudar atacantes a montar uma lista de contas válidas, tornando ataques direcionados a senhas, credential stuffing e phishing mais eficazes. O risco aumenta quando isso é combinado com senhas fracas ou proteções insuficientes no login.

### Medidas de mitigação
- Utilizar mensagens de erro genéricas e consistentes para nomes de usuário e senhas inválidos.
- Evitar diferenças nas respostas que revelem a existência de contas por meio de códigos HTTP, conteúdo ou redirecionamentos.
- Aplicar limitação de tentativas (*rate limiting*) e monitorar atividades suspeitas de autenticação.
- Utilizar autenticação multifator e proteções contra senhas comprometidas.
- Garantir que diferenças de tempo não forneçam um sinal prático para enumeração de contas.

### Referências
- [PortSwigger — Username enumeration](https://portswigger.net/web-security/authentication/password-based#username-enumeration)
- [Laboratório — Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

---

*This write-up documents a completed training exercise in the PortSwigger Web Security Academy. It is not a professional penetration test or an assessment of a real-world target.*

*Este documento registra um exercício concluído no ambiente de treinamento da PortSwigger Web Security Academy. Não representa um teste de invasão profissional nem uma avaliação de um alvo real.*
