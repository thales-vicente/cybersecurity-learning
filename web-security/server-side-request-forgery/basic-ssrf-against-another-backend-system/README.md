# Basic SSRF against another back-end system

[PortSwigger Web Security Academy lab](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-another-backend-system)

## Status

Solved — completed in the PortSwigger Web Security Academy training environment. Apprentice level.

## Vulnerability category

Server-Side Request Forgery (SSRF).

## Summary

This lab demonstrates how an application feature that makes server-side requests can be abused to reach another back-end system. The stock-check functionality exposed a server-side request that could be inspected and manipulated.

## Step-by-step methodology

1. Opened a product page and clicked **Check stock**.
2. Intercepted the HTTP request/response flow in Burp Suite and sent the relevant request to **Repeater**.
3. Inspected the request in Repeater and identified the `stockApi` parameter, which indicated the back-end stock API destination.
4. Entered the target IP address and port in the stock API destination.
5. Sent the request to **Intruder** and configured an attack to enumerate the fourth octet of the IP address, looking for the back-end host that produced the expected response.
6. After identifying the address from the response, sent the successful request back to **Repeater** for further modification.
7. In Repeater, appended the path `delete?username=carlos` to the discovered destination URL and sent the request.
8. The lab confirmed completion.

## Tools used

- Burp Suite Proxy — intercepting the application's HTTP traffic.
- Burp Suite Repeater — inspecting and manually modifying requests.
- Burp Suite Intruder — testing candidate values for the fourth IP octet in the lab environment.

## Key takeaway

SSRF can allow an attacker to make an application server send requests to other systems reachable from its network environment. Features such as stock checking should not allow users to freely control internal request destinations.

## Defensive considerations

- Use strict allowlists for permitted destinations and services.
- Restrict server-side outbound network access to only required hosts and ports.
- Block access to sensitive internal address ranges and services where not explicitly needed.
- Validate and normalize destination URLs and IP addresses after parsing.
- Monitor server-side requests for unusual destinations, ports, paths, and request patterns.
- Avoid exposing internal service addresses or trusting client-controlled destination parameters.

## Scope

All testing described here was performed only in the intentionally vulnerable PortSwigger training lab. No external systems were targeted.

---

# SSRF básico contra outro sistema de back-end

[Laboratório da PortSwigger Web Security Academy](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-another-backend-system)

## Status

Resolvido — concluído no ambiente de treinamento da PortSwigger Web Security Academy. Nível Apprentice.

## Categoria da vulnerabilidade

Server-Side Request Forgery (SSRF), ou falsificação de requisição do lado do servidor.

## Resumo

Este laboratório demonstra como uma funcionalidade que realiza requisições do lado do servidor pode ser abusada para alcançar outro sistema de back-end. A funcionalidade de verificação de estoque expunha uma requisição do servidor que pôde ser inspecionada e modificada.

## Metodologia passo a passo

1. Acessei a página de um produto e cliquei em **Check stock (Verificar estoque)**.
2. Interceptei o fluxo de requisições HTTP com o Burp Suite e enviei a requisição relevante para o **Repeater**.
3. Analisei a requisição no Repeater e identifiquei o parâmetro `stockApi`, que indicava o destino da API de estoque do back-end.
4. Inseri o endereço IP de destino e a porta na URL da API de estoque.
5. Enviei a requisição para o **Intruder** e configurei um ataque para testar valores do quarto octeto do endereço IP, procurando o host de back-end que retornasse a resposta esperada.
6. Depois de identificar o endereço pela resposta, enviei a requisição bem-sucedida novamente para o **Repeater** para continuar a modificação.
7. No Repeater, acrescentei o caminho `delete?username=carlos` à URL de destino e enviei a requisição.
8. A plataforma confirmou a conclusão do laboratório.

## Ferramentas utilizadas

- Burp Suite Proxy — interceptação do tráfego HTTP da aplicação.
- Burp Suite Repeater — análise e modificação manual das requisições.
- Burp Suite Intruder — teste de valores candidatos para o quarto octeto do IP no ambiente do laboratório.

## Principal aprendizado

SSRF pode permitir que um invasor faça o servidor de uma aplicação enviar requisições a outros sistemas acessíveis a partir do ambiente de rede do servidor. Funcionalidades como verificação de estoque não devem permitir que usuários controlem livremente os destinos das requisições internas.

## Medidas defensivas

- Utilizar listas de permissão estritas para destinos e serviços autorizados.
- Restringir o tráfego de saída do servidor apenas aos hosts e portas necessários.
- Bloquear o acesso a faixas de endereços e serviços internos sensíveis quando não forem explicitamente necessários.
- Validar e normalizar URLs e endereços IP de destino após o parsing.
- Monitorar requisições do servidor para destinos, portas, caminhos e padrões incomuns.
- Evitar expor endereços de serviços internos ou confiar em parâmetros de destino controlados pelo cliente.

## Escopo

Todos os testes descritos foram realizados exclusivamente no laboratório intencionalmente vulnerável da PortSwigger. Nenhum sistema externo foi alvo dos testes.
