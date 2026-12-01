# PDSL — Protocolo de Distribuição e Sincronização de Leitura

O PDSL é uma especificação aberta, em português, para distribuir livros digitais
em diferentes formatos e sincronizar o progresso de leitura entre clientes e
servidores independentes. Este repositório contém somente a especificação: não
inclui um servidor nem um cliente.

## Documentos

- [Especificação do protocolo](docs/especificacao.md): comportamento normativo,
  recursos, sincronização, segurança e plano de evolução.
- [Contrato OpenAPI](docs/openapi.yaml): descrição legível por máquinas da API
  HTTP, útil para ferramentas de geração e agentes de IA.
- [Guia de integração com IA](docs/guia-ia.md): fluxo seguro para usar os
  documentos na criação futura de servidores e clientes.

## Estado

Esta é uma proposta inicial, versão `1.0.0` da especificação. As implementações
devem consultar a especificação e o contrato OpenAPI em conjunto. Nenhum dos
dois documentos autoriza presumir comportamentos que não estejam descritos.
