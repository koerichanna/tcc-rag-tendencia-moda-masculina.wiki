# Rastreabilidade RFC

Esta página liga o que foi proposto na [RFC](https://github.com/annakoerich/Relatorio_Final_PAC-VII_2026-1),
*"Arquitetura baseada em Retrieval-Augmented Generation para análise de tendências e geração de
recomendações no varejo de moda masculina"* (Proposta de Portfólio, PAC VII, 2026/1), ao que está
implementado na branch `main`.

Arquivos `.py` e as pastas `pipeline/`, `tests/` e `data/` citados abaixo ficam em `apps/backend/`.

**Legenda:** ✅ implementado como proposto · 🟡 implementado com mudança ou em parte · ❌ não implementado

---

## Módulos da proposta (RFC, Figura 1)

| Módulo da RFC | O que a RFC descreve | Situação | Implementação |
| :--- | :--- | :---: | :--- |
| 1. Fontes de dados | Coleta de informações sobre moda masculina em redes sociais (Instagram, TikTok, Pinterest, YouTube), e-commerce, sites, blogs e bases públicas | 🟡 | A coleta ficou concentrada numa base pública: o **Google Trends** (interesse de busca semanal no Brasil, 53 termos, 5 anos), em `pipeline/coleta_trends.py`. Redes sociais e e-commerce não são coletados. Ver [O que mudou](#o-que-mudou-em-relação-à-proposta). |
| 2. Processamento | Limpeza, normalização, extração de informações e geração de embeddings | ✅ | `pipeline/preprocessamento.py` calcula variação em 12 meses, volatilidade, sazonalidade, score e risco; `embeddings.py` gera os embeddings com um modelo multilíngue |
| 3. RAG | Recuperação de contexto em banco vetorial e geração com LLM via LangChain | ✅ | Busca híbrida (vetorial + BM25) no ChromaDB em `busca.py` e `vector_db.py`; geração com o Gemini via LangChain em `rag_engine.py` ([Motor de Regras](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina#como-a-recomendação-é-montada)) |
| 4. Recomendações | Geração de insights e sugestões para o lojista, com explicação | ✅ | Recomendação com diagnóstico, ação, risco, justificativa e fontes; checagem de coerência em `coerencia.py` |
| 5. Dashboard do lojista | Visualização interativa das análises e recomendações | ✅ | Aba **Visão Geral & Briefing IA**: KPIs, distribuição de risco, principais tendências, histórico e briefing executivo |

---

## Arquitetura e tecnologias (RFC, seção 3.2 e Figura 3)

| Componente da RFC | Situação | Implementação |
| :--- | :---: | :--- |
| Aplicação web em React | ✅ | React 19 + Vite (`apps/frontend/`), servido por Nginx |
| API REST em Python com FastAPI | ✅ | `main.py`, `usuarios.py` |
| Módulo de coleta em Python | ✅ | `pipeline/coleta_trends.py`, agendado toda segunda-feira no GitHub Actions e executado na VM (ADR 0002) |
| PostgreSQL para dados estruturados | ✅ | PostgreSQL 16, schema versionado com Alembic |
| ChromaDB para documentos e embeddings | ✅ | ChromaDB persistente |
| LangChain integrado a um LLM | ✅ | LangChain + Google Gemini (OpenAI como alternativa) |
| Desenvolvimento modular e validação gradual | ✅ | Módulos separados por responsabilidade; testes automatizados por módulo e pipeline de CI |

Além do que a RFC previa, o projeto ganhou: login com perfis e JWT, limite de requisições,
HTTPS, homologação e produção separadas na Azure, deploy automático, backup diário e
monitoramento com Prometheus e Grafana ([Requisitos](Requisitos), RNF01 a RNF13).

---

## Funcionalidades citadas no texto da RFC

| Trecho da RFC | Situação | Implementação |
| :--- | :---: | :--- |
| Recomendações contextualizadas para o lojista (seção 3.1) | ✅ | RF11 a RF13 |
| Explicações sobre os fatores de cada recomendação (seções 3.1 e 3.1.1) | ✅ | Justificativa e fontes em toda resposta (RF13, RNF06) |
| Análise de produtos, estilos, cores e marcas em evidência (seção 3.1) | 🟡 | A base cobre peças, estilos e paletas de cor (ex.: "Paleta de Cores Terrosas e Tons Naturais"); marcas não são analisadas |
| Dashboard com indicadores, gráficos e relatórios (seção 3.1) | 🟡 | Indicadores, distribuição de risco e briefing executivo (RF18, RF20); não há módulo de relatórios exportáveis |
| Produtos com potencial de crescimento (seção 3.1) | ✅ | Principais tendências por score no painel; risco Baixo para peças em alta estável (RN02) |
| Uso de dados externos atualizados (Tabela 1) | ✅ | Coleta semanal automática do Google Trends (RF21) |
| Atualização automática das recomendações (Tabela 1) | ✅ | Score e risco recalculados toda semana; o vínculo produto–tendência é refeito a cada ingestão (RF08) |
| Processamento de Linguagem Natural (Tabela 1) | ✅ | Perguntas em linguagem natural, embeddings multilíngues e BM25 |
| Suporte para pequenos lojistas (Tabela 1) | ✅ | Sistema voltado a um lojista, com estoque próprio cadastrado (RF07, RF08) |
| Recomendação personalizada de roupas (Tabela 1) | 🟡 | A recomendação é personalizada para a **loja** (cruza tendência com o estoque dela), não para o consumidor final |
| Análise de comportamento do usuário (Tabela 1) | 🟡 | O comportamento analisado é o de busca no Google (agregado); não há análise do comportamento de clientes da loja |
| Integração com e-commerce (Tabela 1) | ❌ | Não há integração com plataformas de e-commerce; o estoque é cadastrado no próprio sistema |
| Machine Learning e Deep Learning (Tabela 1) | 🟡 | Usa modelos pré-treinados (embeddings de transformer e LLM); não há modelo treinado pelo projeto |
| Desenvolvimento da autenticação e gerenciamento de usuários (Tabela 2) | ✅ | RF01 a RF06 |
| Testes funcionais e integração (Tabela 2) | ✅ | Testes automatizados com PostgreSQL, testes de interface com Playwright e avaliação do RAG no CI |
| Integrar informações internas, como estoque (seção 5, trabalhos futuros) | ✅ | Antecipado: o estoque da loja já entra em cada recomendação. O histórico de vendas continua como trabalho futuro |

---

## Hipótese e métricas de avaliação

A RFC propõe que um sistema RAG integrado a fontes de dados melhore a decisão de compra de
pequenos lojistas, identificando tendências, gerando recomendações mais consistentes e
interpretáveis (seção 1, Hipótese).

| O que a RFC espera | Onde é medido | Resultado |
| :--- | :--- | :--- |
| Recuperar a informação relevante da base | [Avaliação do RAG](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/avaliacao_rag.md), 105 perguntas | Tendência certa entre as 3 primeiras em 75,2% das perguntas (96,2% nas paráfrases) |
| Recomendações mais consistentes | Avaliação da geração, com e sem RAG | Sem RAG, o Gemini acertou cerca de 29% dos riscos; com RAG, acima de 90% |
| Recomendações interpretáveis | Formato da resposta e checagem de coerência | Toda resposta traz justificativa e fontes; contradições com o risco são corrigidas e avisadas |
| Melhorar a decisão do lojista e reduzir erros de estoque | Validação com o lojista (Tabela 2) | ❌ Ainda não medido: a avaliação foi feita pela autora, sem lojistas reais ([Limitações](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/limitacoes.md), item 3) |

---

## Desafios previstos na RFC (seção 5)

| Desafio | Como foi tratado |
| :--- | :--- |
| Obter e integrar dados de diferentes plataformas | A coleta ficou no Google Trends, que é público, gratuito e reproduzível. As coletas brutas são versionadas em `apps/backend/data/raw/` |
| Qualidade e atualização das informações | Coleta semanal automática, com até 3 tentativas por termo; termos com dados esparsos recebem risco Alto em vez de uma variação enganosa |
| Recomendações relevantes e interpretáveis | Busca híbrida avaliada com 105 perguntas; justificativa e fontes obrigatórias; checagem de coerência com o risco |
| Validar a efetividade das análises | Avaliação automática da recuperação e da geração, com teste estatístico (McNemar). A validação com lojistas continua pendente |
| Não substituir a experiência do gestor | O sistema se apresenta como apoio à decisão: mostra os números e o motivo, e a decisão fica com o lojista |

---

## O que mudou em relação à proposta

| Proposta na RFC | Como ficou | Registro |
| :--- | :--- | :--- |
| Coletar dados de redes sociais, e-commerce, sites e blogs | Coleta só no Google Trends; as descrições das peças são textos sintéticos, com a origem marcada em cada registro | [data/README.md](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/apps/backend/data/README.md): não existe base pública que descreva produtos e tendências de moda masculina em português, e relatórios como os da WGSN são pagos e não podem ser redistribuídos |
| Estudo de caso numa loja de moda masculina: conversas iniciais com o proprietário para levantar requisitos, alinhamentos periódicos e validação dos resultados | As conversas iniciais estão descritas na RFC (seção 3, Metodologia). Os alinhamentos periódicos e a validação com o lojista não foram feitos; a avaliação foi feita pela autora, com um conjunto de 105 perguntas | [Limitações](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/limitacoes.md), item 3 |
| Integração com e-commerce | Estoque cadastrado no próprio sistema | [Requisitos](Requisitos), Fora do escopo |
| Busca semântica (vetorial) | Busca híbrida: vetorial + BM25, combinadas por Reciprocal Rank Fusion | [Avaliação do RAG](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/avaliacao_rag.md): a híbrida teve o melhor hit@3 e o melhor resultado nas paráfrases |
