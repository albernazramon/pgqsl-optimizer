# API de Otimização de Consultas SQL (Arquitetura DDD)

Esta API permite otimizar consultas SQL, sugerindo melhorias com base no esquema do banco de dados e informações adicionais do manual do PostgreSQL via RAG (Retrieval-Augmented Generation).

## Estrutura do Projeto

O projeto segue os princípios da Arquitetura Limpa e DDD:

- `domain/`: Entidades e interfaces de negócio (Contratos).
- `application/`: Casos de uso da aplicação (Lógica principal).
- `infrastructure/`: Implementações concretas de adaptadores (LLM, RAG).
- `presentation/`: Interface de entrada (API FastAPI).

## Como executar

Esta API foi projetada para se conectar a um banco de dados PostgreSQL **já existente** ou receber os metadados via API. Não é necessário subir containers Docker para a API funcionar.

1. Instale as dependências:

```bash
pip install -r requirements.txt
```

2. Configure o arquivo `.env` na pasta `back-end`:
   - `GOOGLE_API_KEY`: Sua chave da API do Google (Gemini).
   - `PINECONE_API_KEY`: Sua chave da API do Pinecone.
   - `PINECONE_INDEX_NAME`: Nome do índice no Pinecone.
   - `DB_HOST`, `DB_PORT`, etc: (Opcional) Dados de conexão com seu banco PostgreSQL existente.

3. Execute a API:

```bash
cd back-end
python src/presentation/api.py
```

## Suporte a outras LLMs (Claude Sonnet, GPT-4, etc.)

Graças à Arquitetura Hexagonal (Ports & Adapters) utilizada, trocar ou adicionar um novo provedor de LLM é simples:

1. **Criar um novo Adaptador**: Em `src/infrastructure/`, crie um novo arquivo (ex: `llm_anthropic_adapter.py`) que implemente a interface `ILLMOptimizer` definida em `src/domain/interfaces.py`.
2. **Implementar o método**: O método `generate_optimization` deve receber os parâmetros e retornar a string com a resposta da LLM. Você pode usar qualquer biblioteca (LangChain, SDK oficial da Anthropic, OpenAI, etc.).
3. **Injeção de Dependência**: No arquivo `src/presentation/api.py`, instancie o seu novo adaptador e passe-o para o `OptimizeQueryUseCase`.

**Exemplo de troca no `api.py`**:

```python
# De:
optimizer = ExternalLLMOptimizer(api_key=api_key)
# Para:
optimizer = AnthropicLLMOptimizer(api_key=anthropic_key, model="claude-3-5-sonnet-20240620")
```

## Geração do RAG (Manual do PostgreSQL)

O sistema utiliza RAG para fornecer contexto especializado sobre o PostgreSQL. Existem duas opções para gerar e utilizar este conhecimento:

### 1. Geração Local (Ollama + ChromaDB)

- **Caso de Uso**: Desenvolvimento local, privacidade total, sem custos de API.
- **Funcionamento**: Utiliza o Ollama rodando localmente para gerar embeddings (`nomic-embed-text`) e armazena em um banco vetorial SQLite local (`ChromaDB`).
- **Como gerar**:
  ```bash
  python RAG/gerar_rag.py
  ```
  _Certifique-se de que o Ollama está rodando e o modelo `nomic-embed-text` está baixado._

### 2. Geração em Nuvem (Gemini API + Pinecone)

- **Caso de Uso**: Produção, maior escalabilidade, performance superior de busca sem carga no hardware local.
- **Funcionamento**: Utiliza a API do Google Gemini para gerar embeddings de alta dimensão e armazena no banco vetorial gerenciado `Pinecone`.
- **Como gerar**:
  ```bash
  python RAG_GOOGLE/upload_to_pinecone.py
  ```

## Sobre o Pinecone

O **Pinecone** é um banco de dados vetorial (Vector Database) gerenciado na nuvem. Ele é essencial para o RAG em escala pois permite realizar buscas de similaridade de forma extremamente rápida.

### O que é necessário para subir o banco para o Pinecone:

1. **Conta no Pinecone**: Crie uma conta gratuita em [pinecone.io](https://www.pinecone.io/).
2. **API Key**: Obtenha sua chave de API no painel do Pinecone.
3. **Índice**: O script `upload_to_pinecone.py` criará automaticamente o índice se ele não existir, mas você pode criar manualmente com as seguintes configurações:
   - **Dimensão**: 3072 (necessário para o modelo `models/gemini-embedding-001`).
   - **Métrica**: Cosine.
4. **Variáveis de Ambiente**: Configure `PINECONE_API_KEY` e `PINECONE_INDEX_NAME` no seu `.env`.

## Testando a API com o Swagger

**Swagger UI** (OpenAPI) disponível em:  
[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

Exemplo de payload para o endpoint `/optimize`:

```json
{
  "query": "SELECT * FROM orders WHERE o_orderstatus = 'O' AND o_orderdate > '2024-01-01';",
  "schema": "CREATE TABLE orders ( o_orderkey INTEGER PRIMARY KEY, o_custkey INTEGER, o_orderstatus CHAR(1), o_totalprice DECIMAL, o_orderdate DATE );",
  "additional_info": "A tabela 'orders' possui 10 milhões de registros e não possui índices além da chave primária."
}
```
