# ChromaDB Indexing

## Problem

Depois que os PDFs forem extraídos e divididos em chunks, o PoC precisa persistir esses trechos em uma base vetorial local para permitir recuperação sem reprocessar tudo a cada pergunta.

A indexação deve preservar os metadados necessários para que as respostas do chatbot consigam citar fontes verificáveis.

## Intended Behavior

A ingestão deve gerar embeddings dos chunks usando Google Gemini e gravar documentos, embeddings e metadados em uma coleção ChromaDB local.

Configurações esperadas:

- `GEMINI_API_KEY`;
- `GEMINI_EMBEDDING_MODEL`;
- `CHROMA_PATH`;
- `COLLECTION_NAME`;
- `MATERIALS_DIR`.

Cada item indexado deve ter um identificador estável baseado no arquivo, página e índice do chunk. Reexecutar a ingestão para o mesmo material não deve criar duplicatas ilimitadas.

## Non-Goals

- Não implementar chat ou geração de resposta.
- Não trocar ChromaDB por outro armazenamento vetorial.
- Não usar Gemini File Search.
- Não criar sincronização remota, multiusuário ou painel de administração.
- Não commitar conteúdo gerado em `chroma_db/`.

## Acceptance Criteria

- O comando de ingestão cria ou abre a coleção configurada por `COLLECTION_NAME`.
- Embeddings são gerados com o modelo configurado por `GEMINI_EMBEDDING_MODEL`.
- Chunks são persistidos em `CHROMA_PATH`.
- Metadados `source_file`, `page` e `chunk_index` são preservados no ChromaDB.
- A ausência de `GEMINI_API_KEY` falha cedo com erro claro e sem expor segredos.
- Reexecutar a ingestão do mesmo PDF não cria entradas duplicadas para o mesmo `source_file`, `page` e `chunk_index`.
- Arquivos e dados gerados em `chroma_db/` permanecem fora do versionamento.

## Data, Security, and Privacy

- Secrets involved: `GEMINI_API_KEY` é obrigatória e nunca deve ser impressa.
- User-provided materials involved: texto extraído dos PDFs é enviado à Gemini API para embeddings; isso deve estar claro para validação do PoC.
- Generated data involved: embeddings e metadados em `chroma_db/` são dados gerados e não devem ser commitados.
- Logging restrictions: não registrar embeddings, textos completos de chunks, prompts ou valores de `.env`.

## Implementation Notes

- Estender `app/ingest.py` após a spec de PDF ingestion.
- Criar `app/config.py` para centralizar variáveis de ambiente e defaults documentados em `.env.example`.
- Criar `app/gemini_client.py` ou helper equivalente apenas se isso simplificar chamadas de embeddings.
- Criar `app/chroma_store.py` se a lógica de coleção, upsert e consulta ficar grande demais para `ingest.py`.
- Preferir `upsert` ou estratégia equivalente para evitar duplicidade por ID estável.

## Verification

- Configurar `.env` local com `GEMINI_API_KEY` real sem versionar o arquivo.
- Adicionar um PDF pequeno em `data/materials/` sem versioná-lo.
- Executar:

```bash
python -m app.ingest
```

- Confirmar que `chroma_db/` recebe dados localmente.
- Reexecutar o comando e confirmar que a contagem de documentos da coleção não cresce indevidamente para o mesmo PDF.
- Executar um teste ou verificação manual que leia metadados da coleção sem imprimir texto completo dos materiais.
- Verificar `git status --short` e confirmar que materiais e dados ChromaDB gerados não estão sendo adicionados ao versionamento.
