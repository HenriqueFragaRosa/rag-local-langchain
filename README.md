# RAG local com LangChain e Ollama

Assistente que responde perguntas sobre documentos usando **RAG (Retrieval-Augmented Generation)**, com o modelo de linguagem rodando **100% localmente**: sem API paga e sem enviar dados a terceiros.

> 🚧 **Em desenvolvimento.** Projeto de estudo construído etapa por etapa. Veja o [andamento](#andamento).

## Sobre o projeto

Modelos de linguagem só conhecem o que aprenderam no treinamento. Eles não sabem nada sobre os documentos de uma empresa e, quando não sabem, costumam inventar uma resposta convincente. O RAG resolve isso: antes de responder, o sistema busca nos documentos os trechos relevantes e entrega esses trechos ao modelo, que responde com base neles e cita a fonte.

Este projeto implementa esse pipeline do início ao fim, com um objetivo específico: **entender cada etapa por dentro**, em vez de apenas consumir uma API pronta. Ele parte do curso *Arquiteturas RAG com LLMs* da Alura, mas troca a API da OpenAI por modelos abertos executados localmente com o [Ollama](https://ollama.com).

### Por que rodar localmente

- **Privacidade:** os documentos e as perguntas não saem da máquina. É o requisito para aplicar a técnica a dados sensíveis, como informações contábeis e fiscais.
- **Custo zero por uso:** dá para testar e repetir experimentos sem cobrança por chamada.
- **Visibilidade:** consigo medir tempo de resposta e uso de memória e trocar modelos para comparar resultados.

## Arquitetura

```mermaid
flowchart LR
    subgraph Indexação
        A[Documentos<br/>PDF / texto] --> B[Divisão em trechos<br/>chunking]
        B --> C[Embeddings<br/>bge-m3]
        C --> D[(Banco vetorial<br/>Chroma)]
    end
    subgraph Consulta
        E[Pergunta] --> F[Embedding<br/>da pergunta]
        F --> G[Busca por<br/>similaridade]
        D --> G
        G --> H[Prompt com os<br/>trechos encontrados]
        H --> I[LLM local<br/>qwen3:8b]
        I --> J[Resposta<br/>com fontes]
    end
```

## Tecnologias

| Ferramenta | Uso |
|---|---|
| Python e [uv](https://docs.astral.sh/uv/) | Linguagem e gerenciamento do ambiente |
| [LangChain](https://www.langchain.com) | Orquestração das etapas do pipeline |
| [Ollama](https://ollama.com) | Execução local dos modelos |
| `bge-m3` | Modelo de embeddings multilíngue, com bom desempenho em português |
| `qwen3:8b` | Modelo de linguagem que gera as respostas |
| [Chroma](https://www.trychroma.com) | Banco vetorial para armazenar e buscar os trechos |

Ambiente de desenvolvimento: MacBook Air M5 com 16 GB de memória, com os modelos rodando na GPU integrada.

## Andamento

- [ ] Configuração do ambiente
- [ ] Leitura de documentos (PDF e texto)
- [ ] Divisão do texto em trechos (chunking)
- [ ] Geração de embeddings
- [ ] Armazenamento e busca no banco vetorial
- [ ] Geração da resposta com citação das fontes
- [ ] Comparação das respostas com e sem RAG
- [ ] Ajuste de parâmetros: tamanho dos trechos, número de trechos buscados e reranking
- [ ] Interface para uso fora do terminal

## Como executar

As instruções serão adicionadas conforme as etapas forem concluídas.

## Aprendizados

Esta seção registra o que cada etapa ensinou, com os testes e resultados obtidos.

## Documentos de teste

| Arquivo | Origem |
|---|---|
| `files_library/Regras_do_Jogo_2023_24.pdf` | *Regras do Jogo 2023/24*, publicação de [The International Football Association Board (IFAB)](https://www.theifab.com). Obtido no [site da Federação Paulista de Futebol](https://futebolpaulista.com.br/Repositorio/Arbitro/REGRAS/RegrasJogo/Regras_do_Jogo_2023_24.pdf). |

Todos os direitos sobre os documentos pertencem aos seus autores. Eles estão aqui apenas como material de teste para fins de estudo.

## Autor

**Henrique Fraga da Rosa**: [LinkedIn](https://www.linkedin.com/in/henriquefragar/)
