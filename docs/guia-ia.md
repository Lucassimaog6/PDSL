# Guia de integração do PDSL com agentes de IA

Este documento orienta o uso de modelos de linguagem para implementar
futuramente clientes ou servidores PDSL. O contrato não substitui revisão
humana, testes de interoperabilidade nem análise de segurança.

## Fontes de verdade

1. Use [especificacao.md](especificacao.md) para os requisitos normativos e
   decisões comportamentais.
2. Use [openapi.yaml](openapi.yaml) para caminhos, parâmetros, esquemas e
   respostas HTTP.
3. Se houver divergência, não invente uma regra: registre a divergência e peça
   decisão aos mantenedores antes de implementar.

O OpenAPI pode ser fornecido a ferramentas compatíveis para geração de
documentação, tipos ou esqueletos de código. Código gerado é apenas um ponto de
partida; não equivale a uma implementação conforme.

## Fluxo recomendado

1. Informe ao agente se o objetivo é um cliente ou um servidor e quais
   linguagens, plataformas e formatos serão suportados.
2. Forneça a especificação e o OpenAPI completos; solicite primeiro um resumo
   dos requisitos aplicáveis e das lacunas, sem gerar código.
3. Peça uma proposta de arquitetura e uma matriz de requisitos para testes.
   Confirme decisões de armazenamento, autenticação e resolução de conflitos.
4. Gere ou altere código em etapas pequenas, vinculando cada mudança a um
   requisito e incluindo testes correspondentes.
5. Revise manualmente autenticação, isolamento entre contas, validação,
   downloads, URLs temporárias, persistência de cursores e conflitos `409`.
6. Execute os testes do projeto e valide solicitações e respostas contra o
   OpenAPI. Não declare conformidade sem testes de interoperabilidade.

## Instrução inicial reutilizável

> Implemente um **[cliente/servidor]** compatível com PDSL 1.0.0 usando os
> documentos fornecidos. Antes de escrever código, liste os requisitos
> aplicáveis, decisões ainda não especificadas e riscos de segurança. Não
> invente endpoints, campos ou regras de sincronização; se a especificação e o
> OpenAPI divergirem, pare e relate a divergência. Implemente somente o escopo
> combinado, adicione testes para cada requisito e explique como verificar a
> compatibilidade. Nunca exponha tokens, use HTTPS e preserve conflitos de
> progresso em vez de descartá-los silenciosamente.

## Limites e segurança

- Não forneça tokens reais, dados pessoais ou livros protegidos ao agente.
- Trate respostas, metadados, nomes de arquivo, URLs e código gerado como
  conteúdo não confiável.
- Não permita que um agente ou código gerado remova autenticação, validação,
  isolamento de conta ou tratamento de conflitos para facilitar a implementação.
- Confirme com uma pessoa responsável qualquer decisão que altere o contrato.
