# RAG Source Citations

## Problem

O valor principal do chatbot RAG é permitir que o estudante confira a origem da resposta. Sem uma regra clara para fontes, a API pode retornar referências incompletas, inventadas ou desconectadas dos chunks realmente usados.

Esta spec define como as fontes devem aparecer na resposta e como evitar citações fabricadas.

## Intended Behavior

As fontes retornadas por `POST /chat` devem refletir os chunks recuperados e usados para fundamentar a resposta.

Cada fonte deve conter:

- `file`: nome do arquivo original;
- `page`: número da página quando disponível;
- `chunk_id`: identificador do chunk recuperado.

Quando a página não estiver disponível, a API deve omitir o campo opcional ou retornar `null`, conforme o modelo Pydantic escolhido, sem fabricar página.

A resposta textual pode mencionar fontes de forma simples, mas o contrato obrigatório de citações fica no campo estruturado `sources`.

## Non-Goals

- Não implementar citações inline obrigatórias no texto da resposta.
- Não gerar trechos literais longos dos materiais.
- Não criar bibliografia, ABNT, APA ou outro formato acadêmico.
- Não inferir página, disciplina ou tópico quando o metadado não existir.
- Não expor texto completo do chunk em `sources`.

## Acceptance Criteria

- Toda fonte em `sources` corresponde a um chunk recuperado.
- `file` vem de `source_file` e não é inventado.
- `page` vem do metadado do chunk quando disponível.
- `chunk_id` corresponde ao identificador persistido ou recuperado do ChromaDB.
- Fontes duplicadas para o mesmo arquivo, página e chunk não aparecem repetidas na resposta.
- Quando a resposta for de conteúdo não encontrado, `sources` deve ser vazio.
- A API não retorna texto bruto completo de chunks no campo `sources`.

## Data, Security, and Privacy

- Secrets involved: nenhum segredo deve aparecer em fontes ou logs.
- User-provided materials involved: nomes de arquivos podem aparecer como fonte porque são necessários para validação pelo estudante.
- Generated data involved: `chunk_id` e metadados vêm da base ChromaDB local.
- Logging restrictions: não registrar texto completo dos chunks, embeddings, prompts completos ou API keys.

## Implementation Notes

- Implementar após ou junto da spec `chat-endpoint.md`.
- Definir `Source` em `app/schemas.py` com os campos necessários.
- Criar função pequena para normalizar metadados recuperados em fontes de resposta.
- Remover duplicatas preservando a ordem dos chunks mais relevantes.
- Tratar `page` como metadado opcional na camada de schema apenas se o fluxo de ingestão permitir ausência de página.
- Não colocar trechos completos do material na resposta estruturada.

## Verification

- Indexar um PDF com metadados de página.
- Fazer uma pergunta suportada por uma página específica.
- Confirmar que `sources[0].file` corresponde ao PDF usado.
- Confirmar que `sources[0].page` corresponde à página recuperada quando disponível.
- Confirmar que `sources[0].chunk_id` corresponde a um chunk indexado.
- Fazer uma pergunta fora dos materiais e confirmar `sources: []`.
- Confirmar que nenhuma fonte inventada aparece na resposta textual ou estruturada.
