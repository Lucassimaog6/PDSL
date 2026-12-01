# Especificação do PDSL

**Versão:** 1.0.0 (proposta)  
**Estado:** especificação inicial  
**Idioma normativo:** português

## 1. Objetivo e escopo

O Protocolo de Distribuição e Sincronização de Leitura (PDSL) define uma API
HTTP para que servidores e clientes independentes possam catalogar, descobrir
e baixar livros digitais em vários formatos, além de sincronizar o progresso
de leitura de uma pessoa entre seus dispositivos.

Esta especificação define o contrato entre as implementações. Ela não define
um servidor, aplicativo cliente, sistema de contas, catálogo específico ou
método de pagamento. Uma implementação pode fornecer recursos adicionais, mas
não pode alterar o significado dos recursos aqui definidos.

## 2. Linguagem normativa

As palavras **DEVE**, **NÃO DEVE**, **RECOMENDA-SE** e **PODE** expressam,
respectivamente, requisito obrigatório, proibição, recomendação e opção. Os
caminhos e nomes de propriedades usam português sem acentos para manter
compatibilidade ampla; textos, títulos e valores livres podem conter qualquer
caractere Unicode.

## 3. Fundamentos

- A API usa HTTP sobre TLS (HTTPS) e JSON codificado em UTF-8.
- A raiz da API versão 1 é `/api/v1`. Toda mudança incompatível exige uma nova
  versão de API; correções compatíveis podem atualizar esta versão da
  especificação.
- Datas e horários são instantes RFC 3339 em UTC, por exemplo
  `2026-04-15T12:30:00Z`.
- Identificadores de livros são opacos: clientes não devem inferir informação
  a partir deles.
- Servidores podem oferecer catálogo e metadados publicamente. Operações de
  progresso exigem identidade autenticada e isolam os dados por conta.
- A API não depende de um formato de livro específico. Formatos são anunciados
  por livro e identificados por extensão e tipo de mídia.

## 4. Recursos e operações

| Operação | Endpoint | Acesso | Finalidade |
|---|---|---|---|
| Listar livros | `GET /api/v1/livros` | Público | Listar e pesquisar o catálogo com paginação por cursor. |
| Consultar metadados | `GET /api/v1/livros/{livro_id}` | Público | Obter metadados e formatos disponíveis de um livro. |
| Baixar livro | `GET /api/v1/livros/{livro_id}/arquivos/{formato}` | Conforme política do servidor | Baixar o arquivo no formato indicado. |
| Consultar progresso | `GET /api/v1/progresso/{livro_id}` | Autenticado | Ler o progresso da conta no livro. |
| Atualizar progresso | `PUT /api/v1/progresso/{livro_id}` | Autenticado | Criar ou atualizar o progresso, com controle de concorrência. |
| Sincronizar alterações | `GET /api/v1/sincronizacao/progresso` | Autenticado | Obter alterações de progresso desde um cursor. |

O contrato completo de solicitações, respostas e tipos está em
[openapi.yaml](openapi.yaml). Esta seção define os requisitos de comportamento
que complementam o contrato.

### 4.1 Catálogo e metadados

`GET /livros` aceita:

- `busca`: texto para busca em título, autores e identificadores bibliográficos;
- `cursor`: cursor opaco retornado pelo servidor;
- `limite`: quantidade solicitada, de 1 a 100 (padrão 20).

A resposta contém `itens` e `proximo_cursor`; cursor ausente ou nulo indica que
não há próxima página. O servidor pode retornar menos itens que o limite. Os
resultados devem ter ordenação estável durante a navegação por cursor.

Cada livro inclui `id`, `titulo`, `autores`, `idioma`, `formatos` e, quando
conhecidos, `descricao`, `identificadores`, `publicado_em` e `capa_url`.
Propriedades sem valor podem ser omitidas. A lista `formatos` descreve apenas
formatos disponíveis para aquele livro. Cada formato informa `extensao`,
`tipo_midia`, `tamanho_bytes` e `soma_verificacao` quando disponível.

`GET /livros/{livro_id}` retorna os metadados completos ou `404` se o livro não
existir ou não estiver visível para a pessoa solicitante.

### 4.2 Download de arquivos

O endpoint de arquivo responde com o conteúdo binário, `Content-Type` igual ao
tipo de mídia anunciado nos metadados e `Content-Disposition` com um nome de
arquivo seguro. O servidor pode redirecionar para uma URL temporária de download;
nesse caso, o cliente deve seguir redirecionamentos HTTP e não deve persistir
nem compartilhar a URL temporária como se fosse permanente.

Servidores que permitem downloads parciais devem implementar `Range` e responder
com `206 Partial Content` e `Content-Range`. Se não houver suporte, podem
responder com o arquivo completo. Falta de formato disponível retorna `404`;
acesso negado retorna `403` ou `401`, conforme o estado de autenticação.

### 4.3 Autenticação e progresso

Operações de progresso usam o cabeçalho `Authorization` com esquema `Bearer`
sobre HTTPS. A especificação não prescreve como o token é emitido; OAuth 2.0
ou OpenID Connect são recomendados. Servidores devem autorizar cada leitura e
gravação no escopo da conta autenticada e nunca aceitar um identificador de
conta enviado pelo cliente como substituto da identidade autenticada.

Um registro de progresso contém:

- `posicao`: posição de leitura. Para `pagina`, deve ser um inteiro não
  negativo; para `percentual`, um número entre 0 e 100; para `cfi`, uma cadeia
  de caracteres. `unidade` identifica a unidade usada.
- `unidade`: tipo da posição, por exemplo `pagina`, `cfi` ou `percentual`.
- `concluido`: se a pessoa marcou o livro como concluído.
- `atualizado_em`: instante UTC atribuído pelo servidor.
- `versao`: versão opaca do registro atribuída pelo servidor.

`PUT /progresso/{livro_id}` não deve criar efeitos adicionais quando a mesma
gravação é repetida. Na primeira gravação, `versao` deve ser `null`; nas
atualizações, o cliente envia a versão que leu por último. Se essa versão não
corresponder à atual, o servidor retorna `409 Conflict` com o registro atual,
sem descartar silenciosamente a gravação concorrente. Uma repetição com uma
versão já consumida pode retornar `409`, mas não deve sobrescrever o progresso
atual. O cliente deve apresentar ou reconciliar a divergência e então enviar
uma nova atualização baseada na versão atual. O servidor é responsável por
definir `atualizado_em` e `versao`.

### 4.4 Sincronização incremental

`GET /sincronizacao/progresso` aceita o `cursor` da última sincronização
concluída. A resposta inclui alterações da conta, `proximo_cursor` e
`sincronizado_em`. Sem cursor, o servidor retorna o estado conhecido da conta
(sincronização inicial). O cursor é opaco, vinculado à conta e só deve ser
persistido depois de o cliente aplicar todas as alterações daquela resposta.

Para evitar perda de dados, o cliente deve aplicar as alterações recebidas,
enviar alterações locais usando `PUT` com a versão que observou e só então
persistir o cursor retornado quando todas as gravações locais forem aceitas.
Em `409`, deve preservar ambas as versões até reconciliar; não deve avançar o
cursor nem substituir automaticamente o estado local por um estado remoto
conflitante. A exclusão de um livro do catálogo não apaga o progresso já
sincronizado.

## 5. Erros

Erros usam `application/problem+json`, conforme RFC 9457, com `type`, `title`,
`status` e `detail` em português sempre que possível. O campo opcional
`codigo` identifica uma condição de forma estável e `instancia` pode apontar
para a ocorrência. Respostas de erro não devem incluir tokens, dados de outras
contas, caminhos locais nem detalhes internos do servidor.

Códigos HTTP principais:

- `400`: parâmetro ou corpo inválido;
- `401`: autenticação ausente ou inválida;
- `403`: operação não autorizada;
- `404`: recurso inexistente ou indisponível;
- `409`: conflito de versão do progresso;
- `413`: corpo maior que o permitido;
- `429`: limite de requisições excedido; pode incluir `Retry-After`;
- `5xx`: falha do servidor.

## 6. Segurança, privacidade e interoperabilidade

- Servidores e clientes **DEVEM** usar HTTPS e validar certificados TLS.
- Tokens devem ser enviados somente no cabeçalho de autorização, nunca em
  URLs, registros ou mensagens de erro.
- Servidores **DEVEM** validar tamanhos, formatos, identificadores e limites de
  requisição, e **DEVEM** impedir acesso cruzado a dados de contas.
- Clientes **DEVEM** tratar metadados, nomes de arquivos, URLs de capa e
  redirecionamentos como dados não confiáveis. Não devem executar conteúdo de
  livros como código.
- Servidores **DEVEM** limitar a vida útil de links temporários e não devem
  expor credenciais neles. Clientes não devem enviar tokens do PDSL para um
  domínio de download diferente sem autorização explícita.
- Implementações devem documentar formatos suportados, política de retenção de
  progresso e requisitos de acesso.
- Campos desconhecidos em respostas devem ser ignorados; clientes não devem
  rejeitar respostas apenas por conterem extensões futuras.

## 7. Versionamento e conformidade

Uma implementação conforme deve implementar listagem, metadados, download dos
formatos anunciados e operações de sincronização autenticadas. Pode declarar
formatos e métodos de autenticação adicionais, sem alterar os definidos aqui.

A versão da especificação usa `MAJOR.MINOR.PATCH`: mudanças incompatíveis
incrementam `MAJOR`; extensões compatíveis incrementam `MINOR`; esclarecimentos
sem mudança de comportamento incrementam `PATCH`. A versão da API permanece no
caminho (`/api/v1`) e só muda em uma revisão incompatível.

## 8. Plano de etapas do protocolo

1. **Definição de objetivos e requisitos:** delimitar catálogo, metadados,
   formatos, autenticação e sincronização; resultado: escopo desta proposta.
2. **Contrato inicial e revisão:** estabilizar nomes, operações, erros e
   requisitos normativos; resultado: esta especificação e o OpenAPI 1.0.0.
3. **Revisão de segurança e privacidade:** revisar autorização, isolamento de
   contas, downloads e conflitos; resultado: revisão pública antes de declarar
   a versão estável.
4. **Validação de interoperabilidade:** validar o contrato com implementadores
   independentes e exemplos de EPUB, PDF e posições de leitura; resultado:
   ajustes compatíveis ou proposta de próxima versão.
5. **Publicação e governança:** publicar versões imutáveis, registrar mudanças
   e receber propostas; resultado: processo de manutenção e compatibilidade.
6. **Implementações futuras:** terceiros podem criar servidores e clientes
   usando o contrato; este repositório não implementa nenhum deles.
