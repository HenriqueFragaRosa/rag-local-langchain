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

- [x] Configuração do ambiente
- [x] Leitura de documentos PDF
- [ ] Leitura de documentos de texto
- [x] Divisão do texto em trechos (chunking)
- [x] Geração de embeddings
- [x] Armazenamento e busca no banco vetorial
- [x] Geração da resposta com citação das fontes
- [x] Ajuste de parâmetros: tamanho dos trechos e número de trechos buscados
- [ ] Validação com mais perguntas, incluindo perguntas sem resposta no documento
- [ ] Comparação das respostas com e sem RAG
- [ ] Reranking dos trechos recuperados
- [ ] Interface para uso fora do terminal

## Como executar

As instruções serão adicionadas conforme as etapas forem concluídas.

## Aprendizados

Esta seção registra o que cada etapa ensinou, com os testes e resultados obtidos.

### Projeto 1: agente de regras do futebol

**Pergunta de teste:** "Um jogador pode usar a mão para fazer um gol?"

**Resposta correta, segundo o PDF (Regra 12, pág. 102):** não. A regra diz que "cometerá uma infração o jogador que [...] marcar um gol no adversário diretamente com a mão ou o braço, mesmo que em uma ação acidental". A punição é tiro livre direto.

Mantive a mesma pergunta e mudei uma configuração por vez, sempre com `qwen3:8b` e `bge-m3`. Depois de cada resposta, conferi as afirmações do modelo contra o texto do PDF.

| # | Configuração | Resultado | O que aprendi |
|---|---|---|---|
| 1 | Trechos de 500 caracteres, 3 trechos buscados (`k=3`) | Acertou que não pode, mas errou a punição: disse "tiro livre indireto" | O modelo misturou trechos. A punição veio de uma regra do goleiro dentro da própria área, presente em outro trecho. |
| 2 | Trechos de 500, `k=5` | **Disse que o gol com a mão é válido** | O trecho certo chegou cortado, sem a frase "cometerá uma infração o jogador que:", e o item solto da lista pareceu uma permissão. Os dois trechos a mais eram sobre o goleiro usando as mãos e só trouxeram ruído. **Buscar mais trechos não garante resposta melhor.** |
| 3 | Trechos de 500, `k=3`, `temperature=0` | Inventou "pênalti" e "pênalti direto" e inverteu uma regra do goleiro | Temperatura zero deixa a resposta **consistente, não correta**: ela serve para comparar configurações. Sem a informação nos trechos, o modelo completa com o que "acha" que sabe. |
| 4 | **Trechos de 1000, sobreposição de 200**, `k=3`, `temperature=0` | A busca trouxe a regra completa, mas a resposta disse que o gol com a mão "não é considerado uma infração" e, no fim, que o gol é anulado | Trechos maiores **consertaram a busca**. O erro passou a ser da **geração**: o modelo tinha o texto certo e leu ao contrário. |
| 5 | Igual ao 4, com o raciocínio do Qwen3 ativado explicitamente (`reasoning=True`) | Resposta idêntica, palavra por palavra | Provavelmente o raciocínio já estava ativo por padrão. Mudar um parâmetro sem efeito também é um resultado. |
| 6 | Igual ao 5, com **prompt próprio em português** | **Correta**, com a frase do PDF citada entre aspas | O prompt padrão do `RetrievalQA` é curto e em inglês. Pedir que o modelo use só os trechos, confira a frase que abre cada lista e **cite literalmente o texto** eliminou as invenções. |
| 7 | Igual ao 6, com o banco vetorial usando **similaridade de cosseno** no lugar da distância L2, que é o padrão do Chroma | Os mesmos 3 trechos, na mesma ordem, e a mesma resposta | Os vetores do `bge-m3` saem **normalizados**: medi o comprimento do vetor da pergunta e deu 1,0. Com vetores de comprimento 1, L2 e cosseno colocam os trechos na mesma ordem. Aqui, trocar a métrica não muda o resultado. |

**Conclusões**

- **Separar busca de geração é o primeiro passo para depurar um RAG.** Olhar os trechos recuperados mostra de quem é o erro: se o trecho certo não veio, o problema está no chunking ou na busca; se veio e a resposta errou, está no modelo ou no prompt.
- **Chunking afeta o significado, não só o tamanho.** Uma lista separada da frase que a introduz pode ser lida como o contrário do que diz.
- **Pedir citação literal é uma defesa barata contra invenção.** Para afirmar algo, o modelo precisa encontrar a frase que sustenta a afirmação.
- **Vale conhecer o modelo de embeddings antes de escolher a métrica.** Se os vetores já vêm normalizados, L2 e cosseno ordenam os trechos igual. Também é bom conferir a configuração que ficou gravada no banco: na primeira tentativa escrevi a chave como `"hnsw"` em vez de `"hnsw:space"`, e o Chroma ignorou a chave sem dar erro e manteve L2.
- **Limitação:** este é um teste de uma pergunta só. O próximo passo é validar com mais perguntas, incluindo uma cuja resposta não está no PDF e outras sobre regras com exceções.

## Documentos de teste

| Arquivo | Origem |
|---|---|
| `files_library/Regras_do_Jogo_2023_24.pdf` | *Regras do Jogo 2023/24*, publicação de [The International Football Association Board (IFAB)](https://www.theifab.com). Obtido no [site da Federação Paulista de Futebol](https://futebolpaulista.com.br/Repositorio/Arbitro/REGRAS/RegrasJogo/Regras_do_Jogo_2023_24.pdf). |

Todos os direitos sobre os documentos pertencem aos seus autores. Eles estão aqui apenas como material de teste para fins de estudo.

## Autor

**Henrique Fraga da Rosa**: [LinkedIn](https://www.linkedin.com/in/henriquefragar/)
