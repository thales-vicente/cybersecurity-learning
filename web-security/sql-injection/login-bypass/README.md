# SQL injection vulnerability allowing login bypass

[English](#english) · [Português](#português)

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL injection  
**Status:** Solved

## English

### Overview

This lab demonstrates how SQL injection in an authentication flow can allow an attacker to bypass the login mechanism.

### Approach

1. Opened the lab's login functionality.
2. Used Burp Suite to intercept and inspect the login request.
3. Sent the request to **Burp Suite Repeater**.
4. Modified the request in Repeater to test the SQL injection behavior in the authentication flow.
5. Resent the modified request and verified that the login restriction could be bypassed.
6. Confirmed that the lab was solved.

### Tool used

- Burp Suite Repeater

### Key takeaway

Login queries must use parameterized statements or prepared statements. Applications should never build SQL queries by concatenating untrusted user input. Authentication decisions must be enforced securely on the server side.

### Defensive recommendations

- Use parameterized queries / prepared statements.
- Avoid concatenating user input into SQL statements.
- Return generic authentication errors that do not expose database behavior.
- Apply least-privilege permissions to database accounts.
- Log and monitor suspicious authentication requests.

## Português

### Visão geral

Este laboratório demonstra como uma vulnerabilidade de SQL Injection no fluxo de autenticação pode permitir contornar o mecanismo de login.

### Abordagem utilizada

1. Acessei a funcionalidade de login do laboratório.
2. Utilize o Burp Suite para interceptar e analisar a requisição de autenticação.
3. Enviei a requisição para o **Burp Suite Repeater**.
4. Modifiquei a requisição no Repeater para testar o comportamento da SQL Injection no fluxo de autenticação.
5. Reenviei a requisição modificada e verifiquei que era possível contornar a restrição de login.
6. Confirmei a conclusão do laboratório.

### Ferramenta utilizada

- Burp Suite Repeater

### Principal aprendizado

Consultas de autenticação devem utilizar consultas parametrizadas ou prepared statements. A aplicação não deve montar consultas SQL concatenando entradas não confiáveis do usuário. As decisões de autenticação precisam ser aplicadas de forma segura no servidor.

### Recomendações de prevenção

- Utilizar consultas parametrizadas / prepared statements.
- Não concatenar entradas do usuário em comandos SQL.
- Retornar mensagens de erro genéricas, sem expor o comportamento do banco de dados.
- Aplicar o princípio do menor privilégio às contas do banco de dados.
- Registrar e monitorar requisições suspeitas de autenticação.

---

This write-up describes a controlled PortSwigger Web Security Academy exercise.  
Este relatório descreve um exercício realizado no ambiente controlado da PortSwigger Web Security Academy.
