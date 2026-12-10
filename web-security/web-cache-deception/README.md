# Web Cache Deception | Study Notes

[English](#english) · [Português](#português)

## English

### Overview

Web Cache Deception is a web security issue in which an attacker may trick a cache into storing content that should not be publicly cached. Depending on routing and cache behavior, this can expose information intended for a specific user.

### What I am studying
- How applications process URL paths and file-like extensions.
- How origin servers and caches may interpret the same request differently.
- How cache rules affect whether a response is stored.
- Why user-specific and sensitive responses should not be publicly cached.
- Defensive approaches, including correct cache configuration and appropriate Cache-Control headers.

I am studying this topic through authorized PortSwigger Web Security Academy labs. Individual observations will be added as I complete and document exercises.

## Português

### Visão geral

Web Cache Deception é um problema de segurança web no qual um invasor pode tentar induzir um cache a armazenar conteúdo que não deveria ser armazenado publicamente. Dependendo do roteamento e do comportamento do cache, isso pode expor informações destinadas a um usuário específico.

### O que estou estudando
- Como aplicações processam caminhos de URL e extensões semelhantes às de arquivos.
- Como servidores de origem e caches podem interpretar a mesma requisição de formas diferentes.
- Como regras de cache afetam o armazenamento de uma resposta.
- Por que respostas personalizadas e sensíveis não devem ser armazenadas publicamente.
- Medidas defensivas, incluindo configuração correta do cache e cabeçalhos Cache-Control adequados.

Estou estudando esse tema por meio dos laboratórios autorizados da PortSwigger Web Security Academy. Vou adicionar observações individuais conforme concluir e documentar os exercícios.

Training and testing are performed only in authorized environments.  
Estudos e testes são realizados somente em ambientes autorizados.
