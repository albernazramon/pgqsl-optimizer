# pgqsl-optimizer

Repositório unificado para a ferramenta de otimização de consultas PostgreSQL utilizando RAG (Retrieval-Augmented Generation) e LLMs.

O projeto está dividido em duas partes principais:

- [**back-end/**](./back-end/src/README.md): API FastAPI que processa as consultas, utiliza RAG para buscar contexto no manual do PostgreSQL e sugere otimizações usando LLMs (Gemini, Claude, etc.).
- [**front-end/**](./front-end/README.md): Interface Next.js para interação com a API de otimização.

## Requisitos Gerais

- Python 3.10+ (para o back-end)
- Node.js 18+ (para o front-end)
- Chaves de API para Google Gemini e/ou Pinecone (opcional, conforme configuração)

## Como começar

Consulte os arquivos README individuais em cada pasta para instruções detalhadas de configuração e execução:

1. [Configuração do Back-end](./back-end/src/README.md)
2. [Configuração do Front-end](./front-end/README.md)
