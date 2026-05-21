# Chat Endpoint

## Problem

O PoC precisa expor uma API para que estudantes façam perguntas em português e recebam respostas baseadas nos materiais indexados. O endpoint deve provar o fluxo RAG principal: pergunta, recuperação de contexto, geração com Gemini e retorno com fontes.

O risco principal é o modelo responder com conhecimento geral quando o material recuperado não sustenta a resposta. Para o MVP, a API deve falhar fechada quando o contexto for insuficiente.

## Intended Behavior

A aplicação deve expor `POST /chat`.

A requisição deve receber a pergunta do estudante:

```json
{
  "question": "string"
}
```

A resposta deve conter:

```json
{
  "answer": "string",
  "sources": [
    {
      "file": "string",
      "page": 1,
      "chunk_id": "string"
    }
  ]
}
```

Quando houver contexto suficiente, a resposta deve começar com a resposta direta e trazer uma explicação breve em português. Quando não houver materiais indexados ou a recuperação for fraca, a API deve responder em português que a informação não foi encontrada nos materiais disponíveis.

Resposta padrão para conteúdo não encontrado:

```text
Não encontrei essa informação nos materiais disponíveis. Posso responder melhor se você adicionar o conteúdo da disciplina ou reformular a pergunta com mais detalhes.
```

## Non-Goals

- Não implementar frontend.
- Não implementar histórico de conversa.
- Não implementar autenticação, usuários ou sessões.
- Não aceitar upload de materiais pelo endpoint.
- Não responder usando conhecimento geral do modelo fora do contexto recuperado.
- Não alterar o provedor padrão Gemini ou substituir ChromaDB por File Search.

## Acceptance Criteria

- `POST /chat` valida que `question` foi enviada e não está vazia.
- A API consulta a coleção ChromaDB configurada.
- Para pergunta suportada por material indexado, a API retorna resposta em português e pelo menos uma fonte.
- Para pergunta não suportada, a API retorna a mensagem de conteúdo não encontrado e `sources` vazio.
- Quando não houver coleção ou documentos indexados, a API retorna mensagem clara em português sem erro não tratado.
- A resposta não inventa arquivo, página, chunk, disciplina ou tópico.
- A API não imprime pergunta completa, contexto completo, prompts ou respostas em logs normais.

## Data, Security, and Privacy

- Secrets involved: `GEMINI_API_KEY` deve ser usada para geração e nunca retornada ou registrada.
- User-provided materials involved: trechos recuperados dos materiais podem ser enviados à Gemini API para gerar a resposta.
- Generated data involved: ChromaDB local em `chroma_db/` é usado para recuperação.
- Logging restrictions: não registrar prompts completos, texto bruto de chunks, embeddings, API keys ou valores de `.env`.

## Implementation Notes

- Criar ou atualizar `app/main.py` com a rota `POST /chat`.
- Criar `app/schemas.py` para modelos de request, response e source.
- Criar `app/rag.py` para recuperação, montagem de contexto e geração da resposta.
- Usar `app/config.py` para carregar `GEMINI_CHAT_MODEL`, `CHROMA_PATH` e `COLLECTION_NAME`.
- A instrução de sistema deve exigir resposta apenas com base no contexto recuperado.
- Manter o número de chunks recuperados pequeno e configurável internamente no primeiro momento.
- Definir uma regra simples de contexto insuficiente antes de chamar o modelo quando não houver resultados recuperados.

## Verification

- Iniciar a API:

```bash
uvicorn app.main:app --reload
```

- Com um PDF já indexado, enviar uma pergunta respondida pelo material:

```bash
curl -X POST http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"question":"Pergunta respondida pelo material"}'
```

- Confirmar que a resposta está em português e inclui `sources`.
- Enviar uma pergunta fora do material e confirmar a mensagem de conteúdo não encontrado com `sources` vazio.
- Testar `question` vazia e confirmar erro de validação.
- Confirmar que logs não exibem segredos, prompt completo ou texto bruto integral dos materiais.
