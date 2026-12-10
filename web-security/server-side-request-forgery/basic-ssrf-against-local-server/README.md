# Basic SSRF against the local server

[PortSwigger Web Security Academy lab](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost)

## Status

Solved — completed in the PortSwigger Web Security Academy training environment.

## Vulnerability category

Server-Side Request Forgery (SSRF).

## Summary

This lab demonstrates a basic Server-Side Request Forgery scenario: an application can be induced to make a request from the server to a local service. This matters because server-side requests may reach resources that are not directly accessible from an external client.

## Approach and tools

- Used Burp Suite to inspect the application's HTTP traffic.
- Sent the relevant request to Burp Suite Repeater.
- Modified the request so the server attempted to access a local address.
- Re-sent and inspected the response while working through the lab.

## Key takeaway

SSRF occurs when an application makes server-side requests to a destination influenced by user input without sufficient validation. Depending on the server's network position and controls, this can expose internal services or resources.

## Defensive considerations

- Validate destinations using strict allowlists rather than relying on superficial string checks.
- Restrict outbound network access from application servers.
- Block requests to loopback, private, link-local, and other sensitive address ranges where they are not required.
- Normalize and validate URLs after parsing, and account for redirects and DNS resolution.
- Log and monitor unusual outbound requests.

## Scope

This exercise was completed only in the intentionally vulnerable PortSwigger training lab. The technique was not tested against systems outside the authorized environment.

---

# SSRF básico contra o servidor local

[Laboratório da PortSwigger Web Security Academy](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost)

## Status

Resolvido — concluído no ambiente de treinamento da PortSwigger Web Security Academy.

## Categoria da vulnerabilidade

Server-Side Request Forgery (SSRF), ou falsificação de requisição do lado do servidor.

## Resumo

O laboratório demonstra um cenário básico de SSRF: uma aplicação pode ser induzida a realizar uma requisição, a partir do próprio servidor, para um serviço local. Isso é relevante porque requisições feitas pelo servidor podem alcançar recursos que não estão diretamente acessíveis a um cliente externo.

## Abordagem e ferramentas

- Utilizei o Burp Suite para inspecionar o tráfego HTTP da aplicação.
- Enviei a requisição relevante para o Burp Suite Repeater.
- Modifiquei a requisição para que o servidor tentasse acessar um endereço local.
- Reenviei a requisição e analisei a resposta durante a resolução do laboratório.

## Principal aprendizado

SSRF ocorre quando uma aplicação realiza requisições do lado do servidor para um destino influenciado por dados fornecidos pelo usuário, sem validação suficiente. Dependendo da posição do servidor na rede e dos controles existentes, isso pode expor serviços ou recursos internos.

## Medidas defensivas

- Validar destinos com listas de permissão estritas, em vez de depender apenas de verificações superficiais de texto.
- Restringir o acesso de saída à rede nos servidores da aplicação.
- Bloquear requisições para endereços loopback, privados, link-local e outras faixas sensíveis quando não forem necessárias.
- Normalizar e validar URLs após o parsing, considerando redirecionamentos e resolução DNS.
- Registrar e monitorar requisições de saída incomuns.

## Escopo

Este exercício foi realizado exclusivamente no laboratório intencionalmente vulnerável da PortSwigger. A técnica não foi testada contra sistemas fora do ambiente autorizado.
