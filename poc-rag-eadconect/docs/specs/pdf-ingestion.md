# PDF Ingestion

## Problem

O PoC precisa transformar materiais de curso em PDFs em texto estruturado para que a indexação vetorial possa acontecer. O primeiro foco é um fluxo local simples: o usuário adiciona arquivos em `data/materials/` e executa um comando de ingestão.

Sem uma etapa explícita de extração e chunking, o restante do RAG não consegue preservar fontes verificáveis como arquivo, página e índice do trecho.

## Intended Behavior

A aplicação deve ler PDFs em `data/materials/`, extrair texto por página com PyPDF e dividir o conteúdo em chunks com metadados mínimos.

Cada chunk produzido deve conter:

- texto do chunk;
- `source_file`;
- `page`;
- `chunk_index`.

Os metadados opcionais `discipline` e `topic` devem ser aceitos futuramente, mas não precisam ser inferidos automaticamente nesta entrega.

A ingestão deve ser executável por comando local, preferencialmente:

```bash
python -m app.ingest
```

## Non-Goals

- Não suportar upload via API.
- Não suportar formatos além de PDF.
- Não extrair imagens, tabelas complexas ou OCR.
- Não inferir disciplina, tópico ou ementa automaticamente.
- Não gerar resposta de chat.
- Não persistir embeddings ou gravar no ChromaDB nesta spec; isso fica na spec de indexação.

## Acceptance Criteria

- O comando de ingestão varre `MATERIALS_DIR`, com padrão `./data/materials`.
- Arquivos PDF são lidos com PyPDF.
- Páginas sem texto extraível são ignoradas sem quebrar a ingestão do arquivo inteiro.
- Chunks preservam `source_file`, `page` e `chunk_index`.
- `chunk_index` é estável dentro de cada arquivo e página processada.
- Quando não houver PDFs, o comando termina com mensagem clara em português e sem erro não tratado.
- O comando não imprime texto bruto integral dos materiais.

## Data, Security, and Privacy

- Secrets involved: esta etapa não deve ler nem imprimir `GEMINI_API_KEY`.
- User-provided materials involved: PDFs em `data/materials/` são dados do usuário e não devem ser commitados.
- Generated data involved: esta spec não deve gerar `chroma_db/`.
- Logging restrictions: não registrar conteúdo completo dos PDFs, prompts, embeddings ou segredos; logs podem indicar contagem de arquivos, páginas e chunks.

## Implementation Notes

- Criar `app/ingest.py` para o comando e funções de extração.
- Criar `app/config.py` se for necessário carregar `MATERIALS_DIR`.
- Usar chunking simples e legível no primeiro momento, com tamanho e sobreposição definidos como constantes ou configuração interna clara.
- Preferir funções pequenas testáveis, por exemplo:
  - listar PDFs;
  - extrair páginas;
  - criar chunks com metadados.
- Não adicionar ChromaDB nesta entrega para manter o escopo isolado.

## Verification

- Adicionar manualmente um PDF pequeno em `data/materials/` sem versioná-lo.
- Executar:

```bash
python -m app.ingest
```

- Confirmar que o comando informa quantidade de arquivos, páginas e chunks processados.
- Confirmar que nenhum conteúdo bruto integral do PDF aparece no terminal.
- Testar diretório vazio e confirmar mensagem clara.
- Se testes forem adicionados, cobrir extração, chunking e preservação de metadados.
