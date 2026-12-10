# Web Cache Poisoning with an Unkeyed Header

<badge>Completed lab</badge>

[English](#english) · [Português](#português)

**Platform:** PortSwigger Web Security Academy  
**Topic:** Web Cache Poisoning  
**Technique studied:** Unkeyed header — `X-Forwarded-Host`  
**Status:** Solved

Official lab: [Web cache poisoning with an unkeyed header](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-header)

## English

### 1. Objective

The goal was to poison a cached response so that a visitor to the home page would load attacker-controlled JavaScript and execute:

```javascript
alert(document.cookie)
```

### 2. Vulnerability

The application uses the `X-Forwarded-Host` request header to construct an absolute URL for a JavaScript resource. However, this header is not included in the cache key.

This creates a mismatch: the application uses the header to generate part of the response, while the cache does not use that header to distinguish otherwise equivalent requests. A manipulated response can therefore be stored and later served to other visitors.

### 3. Lab methodology

In the authorized PortSwigger lab, I used Burp Suite to inspect the home-page request and test the behavior of the `X-Forwarded-Host` header.

The exercise involved:
1. Inspecting the home-page request and response in Burp Suite.
2. Testing whether the header influenced the JavaScript resource URL in the response.
3. Checking cache behavior through the response headers.
4. Configuring the lab's exploit server to serve the proof-of-concept JavaScript at the expected resource path.
5. Poisoning the cached response and verifying the result in the browser.

### 4. Result

**Solved.** The browser displayed the expected JavaScript alert, confirming that the poisoned cached response caused the supplied proof-of-concept code to execute in the lab.

### 5. Security impact

In a real application, this class of issue could allow an attacker to make cached pages reference an untrusted resource. Depending on the page, resource, and victim context, this may lead to script execution in visitors' browsers, content manipulation, or other client-side impact.

The exact impact depends on the application and the resource being influenced.

### 6. Mitigations

- Do not build security-sensitive absolute URLs from untrusted forwarding headers.
- Validate and allowlist trusted host values at the application and proxy layers.
- Ensure cache keys account for every input that can materially change a response.
- Avoid caching responses that contain user-specific or security-sensitive content.
- Use appropriate cache-control policies and test cache behavior with security-focused cases.

### 7. Key takeaways

- A request header can influence a response even when it is absent from the cache key.
- Cache poisoning requires understanding both application behavior and cache behavior.
- Burp Suite Repeater is useful for comparing responses while testing individual request headers.
- A successful lab demonstrates the importance of validating host-related headers and designing cache keys carefully.

---

## Português

### 1. Objetivo

O objetivo foi envenenar uma resposta armazenada em cache para que um visitante da página inicial carregasse um JavaScript controlado pelo atacante e executasse:

```javascript
alert(document.cookie)
```

### 2. Vulnerabilidade

A aplicação utiliza o cabeçalho `X-Forwarded-Host` da requisição para construir uma URL absoluta de um recurso JavaScript. Entretanto, esse cabeçalho não faz parte da chave de cache.

Isso cria uma divergência: a aplicação utiliza o cabeçalho para gerar parte da resposta, mas o cache não usa esse valor para diferenciar requisições equivalentes. Assim, uma resposta manipulada pode ser armazenada e posteriormente entregue a outros visitantes.

### 3. Metodologia no laboratório

No laboratório autorizado da PortSwigger, utilizei o Burp Suite para inspecionar a requisição da página inicial e testar o comportamento do cabeçalho `X-Forwarded-Host`.

O exercício envolveu:
1. Inspecionar a requisição e a resposta da página inicial no Burp Suite.
2. Testar se o cabeçalho influenciava a URL do recurso JavaScript presente na resposta.
3. Verificar o comportamento do cache por meio dos cabeçalhos da resposta.
4. Configurar o servidor de exploração do laboratório para disponibilizar o JavaScript de prova de conceito no caminho esperado.
5. Envenenar a resposta armazenada em cache e verificar o resultado no navegador.

### 4. Resultado

**Laboratório resolvido.** O navegador exibiu o alerta JavaScript esperado, confirmando que a resposta envenenada em cache fez o código de prova de conceito ser executado no ambiente do laboratório.

### 5. Impacto de segurança

Em uma aplicação real, esse tipo de falha pode permitir que um invasor faça páginas armazenadas em cache apontarem para um recurso não confiável. Dependendo da página, do recurso e do contexto da vítima, isso pode levar à execução de scripts no navegador dos visitantes, manipulação de conteúdo ou outros impactos no lado do cliente.

O impacto exato depende da aplicação e do recurso influenciado.

### 6. Mitigações

- Não construir URLs absolutas sensíveis à segurança a partir de cabeçalhos de encaminhamento não confiáveis.
- Validar e permitir somente valores de host confiáveis nas camadas da aplicação e do proxy.
- Garantir que as chaves de cache considerem todas as entradas capazes de alterar materialmente uma resposta.
- Evitar armazenar em cache respostas que contenham conteúdo personalizado ou sensível.
- Utilizar políticas adequadas de controle de cache e testar seu comportamento em cenários de segurança.

### 7. Principais aprendizados

- Um cabeçalho pode influenciar uma resposta mesmo quando não faz parte da chave de cache.
- Explorar cache poisoning exige compreender tanto o comportamento da aplicação quanto o do cache.
- O Burp Suite Repeater é útil para comparar respostas durante testes de cabeçalhos individuais.
- O laboratório demonstra a importância de validar cabeçalhos relacionados ao host e projetar chaves de cache com cuidado.

---

**Ethical note:** This write-up describes an authorized training lab only.  
**Nota ética:** Esta documentação descreve somente um laboratório de treinamento autorizado.
