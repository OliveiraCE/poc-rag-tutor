# Health Endpoint

## Problem

O PoC precisa de uma validação mínima de que a API FastAPI está executando antes de avançar para ingestão, indexação e chat. Sem um endpoint simples de saúde, fica mais difícil diferenciar problemas de inicialização do serviço de problemas específicos do fluxo RAG.

Este endpoint também servirá como primeiro contrato de API para validar o ambiente local e o devcontainer.

## Intended Behavior

A aplicação deve expor `GET /health` e retornar uma resposta JSON simples indicando que o serviço está ativo.

A resposta deve ser estável, não depender de Gemini, ChromaDB ou arquivos em `data/materials/`, e não deve tentar validar credenciais externas. A verificação de saúde neste primeiro momento é apenas do processo da API.

Formato esperado:

```json
{
  "status": "ok"
}
```

## Non-Goals

- Não validar conexão com Gemini API.
- Não validar existência ou conteúdo de `data/materials/`.
- Não validar coleção ChromaDB.
- Não retornar informações de ambiente, caminhos locais, versões, segredos ou diagnósticos detalhados.
- Não implementar autenticação, frontend ou endpoint administrativo.

## Acceptance Criteria

- `GET /health` retorna HTTP 200 quando a aplicação está executando.
- A resposta contém `status` com valor `"ok"`.
- O endpoint funciona mesmo sem `GEMINI_API_KEY` configurada.
- O endpoint funciona mesmo sem materiais indexados.
- O endpoint não imprime nem retorna valores de `.env`.

## Data, Security, and Privacy

- Secrets involved: nenhum segredo deve ser lido ou retornado por este endpoint.
- User-provided materials involved: nenhum material de `data/materials/` deve ser lido.
- Generated data involved: nenhum dado de `chroma_db/` deve ser lido.
- Logging restrictions: não registrar `.env`, caminhos sensíveis ou diagnósticos detalhados no fluxo normal.

## Implementation Notes

- Criar `app/main.py` com uma instância FastAPI se ainda não existir.
- Manter o endpoint direto e sem dependências externas.
- Se modelos Pydantic forem criados para respostas, manter em `app/schemas.py`; caso contrário, um dicionário simples é suficiente para este endpoint.
- Rodar comandos a partir de `poc-rag-eadconect/`.

## Verification

- Instalar dependências se necessário:

```bash
pip install -r requirements.txt
```

- Iniciar a API:

```bash
uvicorn app.main:app --reload
```

- Validar manualmente:

```bash
curl http://127.0.0.1:8000/health
```

- Resultado esperado:

```json
{"status":"ok"}
```
