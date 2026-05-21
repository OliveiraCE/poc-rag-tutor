# PRD - Chatbot RAG para estudantes

## Status

Rascunho inicial baseado no contexto atual do projeto.

Este PRD descreve o produto esperado para o PoC do chatbot RAG da EAD Conect. Ele deve orientar decisões de produto, escopo de MVP e futuras specs técnicas em `docs/specs/`.

## Resumo

O produto é um chatbot de estudo para estudantes universitários que responde perguntas em português usando materiais de curso adicionados pelo usuário.

O primeiro objetivo é provar que a aplicação consegue carregar PDFs, indexar o conteúdo localmente, recuperar trechos relevantes e gerar respostas fundamentadas com referências de fonte para que o estudante possa verificar a resposta.

## Problema

Estudantes têm dificuldade para encontrar rapidamente respostas confiáveis dentro de materiais extensos de disciplinas, especialmente quando precisam revisar PDFs, apostilas ou conteúdos de apoio antes de uma atividade ou avaliação.

Um chatbot genérico pode responder com conhecimento externo, mas isso não garante aderência ao conteúdo da disciplina. Para este PoC, a resposta precisa ser limitada aos materiais fornecidos, com indicação clara de fontes.

## Público-alvo

O público principal são estudantes universitários que fazem perguntas diretas, incompletas ou informais em português.

O tom do assistente deve ser claro, prático e orientado ao estudo. A experiência deve ajudar o estudante a entender a resposta e conferir a origem no material.

## Objetivos

- Permitir que materiais de curso em PDF sejam ingeridos a partir de `data/materials/`.
- Indexar os materiais localmente usando embeddings do Google Gemini e ChromaDB.
- Responder perguntas de estudantes com base nos materiais indexados.
- Retornar referências de fonte, incluindo arquivo e página quando disponíveis.
- Responder em português por padrão.
- Informar claramente quando a resposta não foi encontrada nos materiais disponíveis.
- Manter o PoC simples, verificável e adequado para evolução por specs pequenas.

## Não objetivos

- Construir um frontend completo no primeiro momento.
- Implementar autenticação multiusuário.
- Criar painel administrativo.
- Fazer crawling automático na web.
- Implementar analytics avançado.
- Fazer fine-tuning de modelo.
- Substituir o fluxo RAG local por Gemini File Search sem decisão explícita.
- Responder a partir do conhecimento geral do modelo quando o conteúdo recuperado for insuficiente.

## Escopo do MVP

O MVP deve cobrir o fluxo mínimo de ponta a ponta:

1. O usuário adiciona PDFs em `data/materials/`.
2. A aplicação extrai texto dos PDFs com PyPDF.
3. O texto é separado em chunks com metadados.
4. A aplicação gera embeddings usando Google Gemini.
5. Os vetores e metadados são persistidos localmente em ChromaDB.
6. Um estudante envia uma pergunta para `POST /chat`.
7. A aplicação recupera chunks relevantes.
8. Gemini gera uma resposta fundamentada apenas no contexto recuperado.
9. A API retorna a resposta em português e as fontes usadas.

Também faz parte do MVP um endpoint `GET /health` para validação básica do serviço.

## Requisitos funcionais

### Ingestão de materiais

- O sistema deve ler arquivos a partir de `data/materials/`.
- O primeiro formato suportado deve ser PDF.
- A extração deve preservar metadados por página quando possível.
- Cada chunk indexado deve incluir `source_file`, `page` e `chunk_index`.
- Quando disciplina ou tópico forem conhecidos, os metadados devem aceitar `discipline` e `topic`.
- A ingestão deve ser executável por comando local, preferencialmente `python -m app.ingest`.

### Indexação e persistência

- O sistema deve usar embeddings gerados pelo Google Gemini.
- O armazenamento vetorial deve usar ChromaDB local em `chroma_db/`.
- O caminho da base vetorial deve ser configurável por `CHROMA_PATH`.
- O nome da coleção deve ser configurável por `COLLECTION_NAME`.
- Dados gerados em `chroma_db/` não devem ser versionados.

### Chat

- A API deve expor `POST /chat`.
- A requisição deve receber a pergunta do estudante.
- A resposta deve conter ao menos `answer` e `sources`.
- A resposta deve começar pela resposta direta e depois trazer uma explicação breve.
- O conteúdo deve ser gerado em português por padrão.
- O modelo não deve usar conhecimento externo quando o contexto recuperado for fraco ou inexistente.

Formato sugerido de resposta:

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

### Fontes e citações

- As fontes retornadas devem corresponder aos chunks usados para fundamentar a resposta.
- O sistema não deve inventar arquivo, página, disciplina, tópico ou citação.
- Quando a página não estiver disponível, a resposta deve usar a melhor referência disponível sem fabricar metadados.

### Conteúdo não encontrado

- Se a resposta não estiver apoiada nos materiais recuperados, o sistema deve informar que a informação não foi encontrada.
- A resposta recomendada para esse cenário é:

```text
Não encontrei essa informação nos materiais disponíveis. Posso responder melhor se você adicionar o conteúdo da disciplina ou reformular a pergunta com mais detalhes.
```

### Configuração

- O sistema deve ler configurações por variáveis de ambiente.
- Variáveis esperadas:
  - `GEMINI_API_KEY`
  - `GEMINI_EMBEDDING_MODEL`
  - `GEMINI_CHAT_MODEL`
  - `CHROMA_PATH`
  - `COLLECTION_NAME`
  - `MATERIALS_DIR`
- Valores reais devem ficar apenas em `.env`.
- Placeholders devem ser documentados em `.env.example`.

## Requisitos não funcionais

### Segurança e privacidade

- O sistema não deve expor valores de `.env`.
- O sistema não deve registrar API keys, prompts completos, textos brutos dos materiais, embeddings ou conteúdo da base ChromaDB.
- Materiais em `data/materials/` não devem ser versionados.
- Dados gerados em `chroma_db/` não devem ser versionados.
- Erros de configuração devem ser claros sem revelar segredos.

### Confiabilidade

- Quando a configuração obrigatória estiver ausente, o sistema deve falhar cedo com erro acionável.
- Quando não houver materiais indexados, o sistema deve responder claramente em vez de fingir que sabe a resposta.
- Quando a recuperação for fraca, o sistema deve priorizar a resposta de conteúdo não encontrado.

### Manutenibilidade

- A implementação deve seguir módulos pequenos em `app/`.
- Mudanças de comportamento devem ter specs focadas em `docs/specs/`.
- O código deve preferir metadados estruturados em vez de strings codificadas.
- Nomes de modelos devem ser configuráveis e não hardcoded na lógica de negócio.

## Experiência esperada

Mesmo sem frontend completo, a experiência de produto deve seguir estas expectativas:

- O estudante faz uma pergunta em linguagem natural.
- A resposta é objetiva e adequada para estudo.
- As fontes ficam visíveis para validação.
- Perguntas fora dos materiais recebem uma negativa clara.
- Estados vazios, como ausência de materiais indexados, são explicados em português.

Se um frontend for criado no futuro, a primeira tela deve ser a experiência de chat, com entrada clara, respostas legíveis, fontes visíveis e status simples dos materiais indexados.

## Critérios de aceite do MVP

- `GET /health` retorna status básico do serviço.
- Um PDF colocado em `data/materials/` pode ser processado pela ingestão.
- A ingestão cria chunks com metadados de arquivo, página e índice.
- A indexação persiste dados em ChromaDB local.
- `POST /chat` responde uma pergunta suportada por um material indexado.
- A resposta de uma pergunta suportada inclui fontes verificáveis.
- Uma pergunta não suportada pelo material recebe uma resposta de conteúdo não encontrado.
- A aplicação não imprime segredos nem conteúdo sensível durante fluxos normais.
- O projeto continua operável com variáveis documentadas em `.env.example`.

## Métricas de sucesso do PoC

As métricas abaixo são propostas para validar o PoC:

- Pelo menos um material PDF real é ingerido com sucesso.
- Pelo menos uma pergunta diretamente respondida pelo material recebe resposta correta com fonte.
- Pelo menos uma pergunta fora do material recebe resposta de conteúdo não encontrado.
- O fluxo completo funciona localmente sem serviços além de Gemini API e ChromaDB local.
- O tempo de resposta é aceitável para uso exploratório em ambiente local.

## Dependências

- Python
- FastAPI
- Uvicorn
- Google GenAI SDK
- Google Gemini API
- ChromaDB
- PyPDF
- python-dotenv

## Riscos e mitigação

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Extração ruim de texto em PDFs | Respostas incompletas ou incorretas | Começar com PDFs simples e registrar limitações por spec |
| Chunks muito pequenos ou grandes | Baixa qualidade de recuperação | Usar chunking simples, mas fácil de ajustar |
| Recuperação com baixa similaridade | Respostas sem base no material | Falhar fechado e responder conteúdo não encontrado |
| Modelo gerar conhecimento externo | Alucinação e perda de confiança | Instrução de sistema restritiva e fontes obrigatórias |
| Exposição de materiais ou segredos em logs | Risco de privacidade | Evitar logs de prompts, textos brutos, embeddings e `.env` |
| Mudança para File Search sem decisão | Perda de controle de metadados e armazenamento | Exigir decisão explícita e spec própria |

## Premissas atuais

- O primeiro uso será local e focado em prova de conceito.
- O usuário adicionará materiais manualmente em `data/materials/`.
- PDFs são suficientes para validar o valor inicial.
- O idioma principal das perguntas e respostas é português.
- ChromaDB local é aceitável para o MVP.
- Google Gemini é o provedor padrão para embeddings e geração de resposta.

## Perguntas abertas

- Quais disciplinas ou cursos devem ser usados como cenário inicial de validação?
- O usuário final do MVP será apenas estudante ou também haverá professor, tutor ou administrador?
- A ingestão deve permanecer apenas por pasta local no PoC ou precisa de upload via API em uma próxima etapa?
- Qual volume inicial de materiais deve ser suportado no PoC?
- Existe exigência de retenção, remoção ou anonimização dos materiais enviados?
- Quais critérios de qualidade definem uma resposta "boa" para o estudante além de conter fonte?
- A resposta deve citar fontes inline no texto ou apenas no campo `sources` da API?
- Há necessidade de separar materiais por disciplina antes do MVP?
- O PoC precisa considerar execução em devcontainer como fluxo oficial de demonstração?

## Próximas specs recomendadas

- `docs/specs/health-endpoint.md`
- `docs/specs/pdf-ingestion.md`
- `docs/specs/chromadb-indexing.md`
- `docs/specs/chat-endpoint.md`
- `docs/specs/rag-source-citations.md`
