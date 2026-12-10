# File Path Traversal — Simple Case

> **Platform:** PortSwigger Web Security Academy  
> **Category:** Directory / Path Traversal  
> **Difficulty:** Apprentice  
> **Status:** Solved  
> **Tooling:** Burp Suite — Proxy and Repeater

## 🇬🇧 English

### Overview
This lab demonstrates a file path traversal vulnerability. The application uses user-controllable input when accessing a file. If that input is not properly validated and constrained, an attacker may manipulate the path to access files outside the intended directory.

### Practical workflow
- Used **Burp Proxy** to intercept and inspect the application's HTTP traffic.
- Used **Burp Repeater** to resend and modify requests while observing the server's responses.
- Completed the PortSwigger lab and verified the **Solved** status.

### Security impact
Depending on the application and its privileges, path traversal can expose sensitive files, such as configuration files or application data. The actual impact depends on which files are reachable and the permissions of the application process.

### Mitigations
- Avoid building filesystem paths directly from untrusted user input.
- Map user-facing identifiers to a fixed set of permitted files.
- Canonicalize paths and verify that the resolved path remains inside the intended directory.
- Apply least-privilege filesystem permissions.
- Reject unexpected path separators and traversal sequences as defense-in-depth, not as the only protection.

### References
- [PortSwigger Web Security Academy — Path traversal](https://portswigger.net/web-security/file-path-traversal)
- [Lab: File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple)

---

## 🇧🇷 Português

### Visão geral
Este laboratório demonstra uma vulnerabilidade de **Path Traversal** (também chamada Directory Traversal). A aplicação utiliza uma entrada controlável pelo usuário ao acessar um arquivo. Quando essa entrada não é validada e restringida corretamente, um atacante pode manipular o caminho para tentar acessar arquivos fora do diretório previsto.

### Metodologia prática
- Utilizei o **Burp Proxy** para interceptar e inspecionar o tráfego HTTP da aplicação.
- Utilizei o **Burp Repeater** para reenviar e modificar requisições, observando as respostas do servidor.
- Concluí o laboratório da PortSwigger e confirmei o status **Solved**.

### Impacto de segurança
Dependendo da aplicação e de suas permissões, Path Traversal pode expor arquivos sensíveis, como arquivos de configuração ou dados da aplicação. O impacto real depende dos arquivos acessíveis e das permissões do processo da aplicação.

### Medidas de mitigação
- Evitar construir caminhos do sistema de arquivos diretamente a partir de entradas não confiáveis.
- Associar identificadores fornecidos pelo usuário a um conjunto fixo de arquivos permitidos.
- Canonicalizar os caminhos e verificar se o caminho resolvido permanece dentro do diretório autorizado.
- Aplicar o princípio do menor privilégio às permissões do sistema de arquivos.
- Rejeitar separadores e sequências inesperadas como defesa adicional, não como única proteção.

### Referências
- [PortSwigger Web Security Academy — Path traversal](https://portswigger.net/web-security/file-path-traversal)
- [Laboratório: File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple)

---

*This is a learning write-up based on a completed training lab. It does not represent a professional penetration test or an assessment of a real-world target.*

*Este é um registro de aprendizado baseado em um laboratório concluído. Não representa um teste de invasão profissional nem uma avaliação de um alvo real.*
