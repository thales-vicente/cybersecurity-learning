# 2FA Simple Bypass

> **Platform:** PortSwigger Web Security Academy  
> **Category:** Authentication — Multi-factor authentication  
> **Difficulty:** Apprentice  
> **Status:** Solved  
> **Tools:** Burp Suite — Proxy and Repeater

## 🇬🇧 English

### Overview
This lab demonstrates an authentication flaw in a multi-factor authentication (MFA) flow. After completing the first login step, the application does not correctly enforce the second-factor verification before allowing access to a protected page. Directly navigating to a page after the first step can therefore bypass the intended 2FA flow.

### Practical workflow
1. Used Burp Proxy to inspect the authentication flow and related HTTP requests.
2. Completed the initial username and password step.
3. Tested direct navigation to a protected page before completing the second-factor step.
4. Observed that the application allowed access without properly enforcing the second factor.
5. Completed the lab and confirmed the **Solved** status.

### Security impact
If the second authentication factor is not enforced on the server for every protected resource, an attacker who has passed the first step may gain access without completing MFA. This weakens the additional protection that MFA is intended to provide.

### Mitigations
- Enforce MFA completion server-side before granting access to any protected resource.
- Track authentication state explicitly and distinguish between partially authenticated and fully authenticated sessions.
- Validate the completed MFA state on every protected request, not only in the user interface.
- Invalidate or restrict partially authenticated sessions appropriately.
- Test direct access to protected routes at every stage of the authentication flow.

### References
- [PortSwigger — Multi-factor authentication vulnerabilities](https://portswigger.net/web-security/authentication/multi-factor)
- [PortSwigger lab — 2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)

---

## 🇧🇷 Português

### Visão geral
Este laboratório demonstra uma falha no fluxo de autenticação multifator (MFA). Após concluir a primeira etapa do login, a aplicação não exige corretamente a verificação do segundo fator antes de permitir o acesso a uma página protegida. Assim, navegar diretamente para uma página após a primeira etapa pode contornar o fluxo de 2FA esperado.

### Metodologia prática
1. Utilizei o Burp Proxy para inspecionar o fluxo de autenticação e as requisições HTTP relacionadas.
2. Concluí a etapa inicial com nome de usuário e senha.
3. Testei o acesso direto a uma página protegida antes de concluir a etapa do segundo fator.
4. Observei que a aplicação permitiu o acesso sem exigir corretamente o segundo fator.
5. Concluí o laboratório e confirmei o status **Solved**.

### Impacto de segurança
Se o segundo fator não for exigido pelo servidor para cada recurso protegido, um atacante que tenha passado pela primeira etapa poderá obter acesso sem concluir o MFA. Isso enfraquece a proteção adicional que a autenticação multifator deveria oferecer.

### Medidas de mitigação
- Exigir a conclusão do MFA no servidor antes de conceder acesso a qualquer recurso protegido.
- Controlar explicitamente o estado da autenticação, diferenciando sessões parcialmente autenticadas de sessões totalmente autenticadas.
- Validar a conclusão do MFA em toda requisição protegida, e não apenas na interface do usuário.
- Invalidar ou restringir adequadamente sessões com autenticação incompleta.
- Testar o acesso direto a rotas protegidas em todas as etapas do fluxo de autenticação.

### Referências
- [PortSwigger — Vulnerabilidades de autenticação multifator](https://portswigger.net/web-security/authentication/multi-factor)
- [Laboratório — 2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)

---

*This write-up documents a completed training exercise in the PortSwigger Web Security Academy. It is not a professional penetration test or an assessment of a real-world target.*

*Este documento registra um exercício concluído no ambiente de treinamento da PortSwigger Web Security Academy. Não representa um teste de invasão profissional nem uma avaliação de um alvo real.*
