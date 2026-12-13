# Remote code execution via web shell upload

[PortSwigger Web Security Academy lab](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload)

## Status

Solved — completed in the PortSwigger Web Security Academy training environment.

## Vulnerability category

Unrestricted or insufficiently validated file upload leading to Remote Code Execution (RCE).

## Summary

The profile picture upload feature did not adequately validate the type of file uploaded. This allowed a PHP file to be uploaded and accessed through the application. Because the server processed the uploaded PHP file, its code executed in the server context.

## Step-by-step methodology

1. Opened the account profile page and used the profile picture upload feature.
2. Uploaded an ordinary image first, while using Burp Suite to capture the related HTTP `GET` and `POST` requests.
3. Sent the relevant request to Burp Suite Repeater to inspect and understand how the uploaded file was referenced.
4. Prepared a PHP web shell for the lab objective. The PHP code used was:

   ```php
   <?php echo file_get_contents('/home/carlos/secret'); ?>
   ```

5. Returned to the website, selected the file containing the PHP code, and uploaded it as the profile picture.
6. In Burp Suite, inspected the `GET` request used to retrieve the uploaded file and changed the requested path to point to the uploaded PHP file.
7. Sent the modified request using Repeater.
8. The server executed the PHP code and the response disclosed the contents of the lab's `secret` file.
9. Submitted the resulting response in the lab flow and the platform confirmed successful completion.

## Tools and techniques

- Burp Suite Proxy — capturing the upload and file retrieval traffic.
- Burp Suite Repeater — inspecting and modifying the request used to access the uploaded file.
- PHP — creating a minimal web shell for the controlled lab objective.

## Key takeaway

A file upload feature that relies on weak or missing validation can allow an attacker to upload executable content. If the application stores uploaded files in a location where the server executes them, this can lead to remote code execution and exposure of sensitive files.

## Defensive considerations

- Use strict server-side allowlists for permitted file extensions and content types.
- Verify file content using reliable file-signature inspection; do not trust the client-supplied Content-Type header or filename.
- Rename uploaded files to server-generated identifiers.
- Store uploads outside the web root or on a separate static file host.
- Ensure uploaded content is never interpreted as executable code.
- Apply least-privilege permissions to the web server process and uploaded-file directories.
- Enforce size limits and perform safe image decoding and re-encoding where appropriate.

## Scope

This exercise was completed only in the intentionally vulnerable PortSwigger training lab. The PHP payload and file access were used solely for the lab's stated objective; no external system was targeted.

---

# Execução remota de código por upload de web shell

[Laboratório da PortSwigger Web Security Academy](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload)

## Status

Resolvido — concluído no ambiente de treinamento da PortSwigger Web Security Academy.

## Categoria da vulnerabilidade

Upload de arquivos sem validação adequada, levando à execução remota de código (RCE).

## Resumo

A funcionalidade de upload da foto de perfil não validava adequadamente o tipo de arquivo enviado. Isso permitiu o envio de um arquivo PHP e seu acesso pela aplicação. Como o servidor processava o arquivo PHP enviado, o código era executado no contexto do servidor.

## Metodologia passo a passo

1. Acessei a página de perfil da conta e utilizei a funcionalidade de upload da foto de perfil.
2. Enviei primeiro uma imagem comum, enquanto utilizava o Burp Suite para capturar as requisições HTTP `GET` e `POST` relacionadas à operação.
3. Enviei a requisição relevante para o Burp Suite Repeater para inspecionar e entender como o arquivo enviado era referenciado.
4. Preparei um web shell em PHP para o objetivo do laboratório. O código utilizado foi:

   ```php
   <?php echo file_get_contents('/home/carlos/secret'); ?>
   ```

5. Voltei ao site, selecionei o arquivo que continha o código PHP e fiz o upload como foto de perfil.
6. No Burp Suite, analisei a requisição `GET usada para recuperar o arquivo enviado e alterei o caminho solicitado para apontar para o arquivo PHP enviado.
7. Enviei a requisição modificada pelo Repeater.
8. O servidor executou o código PHP e a resposta revelou o conteúdo do arquivo `secret` do laboratório.
9. Enviei o resultado conforme o fluxo do laboratório e a plataforma confirmou a conclusão.

## Ferramentas e técnicas

- Burp Suite Proxy — captura do tráfego de upload e recuperação do arquivo.
- Burp Suite Repeater — inspeção e modificação da requisição usada para acessar o arquivo enviado.
- PHP — criação de um web shell mínimo para o objetivo do laboratório controlado.

## Principal aprendizado

Uma funcionalidade de upload que utiliza validação fraca ou inexistente pode permitir o envio de conteúdo executável. Se a aplicação armazena os arquivos em um local onde o servidor os executa, isso pode resultar em execução remota de código e exposição de arquivos sensíveis.

## Medidas defensivas

- Utilizar listas de permissão estritas no servidor para extensões e tipos de arquivo aceitos.
- Verificar o conteúdo do arquivo por meio de sua assinatura; não confiar no cabeçalho Content-Type ou no nome fornecido pelo cliente.
- Renomear arquivos enviados utilizando identificadores gerados pelo servidor.
- Armazenar uploads fora da raiz web ou em um host separado para conteúdo estático.
- Garantir que arquivos enviados nunca sejam interpretados como código executável.
- Aplicar o princípio do menor privilégio ao processo do servidor web e aos diretórios de upload.
- Aplicar limites de tamanho e realizar decodificação e reprocessamento seguro de imagens quando apropriado.

## Escopo

Este exercício foi realizado exclusivamente no laboratório intencionalmente vulnerável da PortSwigger. O payload PHP e o acesso ao arquivo foram utilizados somente para o objetivo declarado do laboratório; nenhum sistema externo foi alvo dos testes.
