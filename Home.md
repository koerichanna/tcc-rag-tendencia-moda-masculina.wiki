# Moda Inteligente

**RAG para decisões de compra no varejo de moda masculina**

| | |
| :--- | :--- |
| **Autora** | Anna Cristina Koerich ([anna.koerich@catolicasc.edu.br](mailto:anna.koerich@catolicasc.edu.br)) |
| **Instituição** | Centro Universitário Católica de Santa Catarina (Católica SC) |
| **Curso** | Bacharelado em Engenharia de Software, 8º período, 2026/2 |
| **Linha de projeto** | Inteligência Artificial |
| **Sistema em produção** | https://tcc-moda-koerich.canadacentral.cloudapp.azure.com |
| **Homologação** | https://staging.52-139-37-198.sslip.io |
| **Repositório** | https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina |
| **Proposta original (RFC)** | https://github.com/annakoerich/Relatorio_Final_PAC-VII_2026-1 |
| **Acesso para avaliação** | ver [README, seção "Acesso para avaliação"](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina#acesso-para-avaliação) |

---

## O problema

Pequenas lojas de moda masculina costumam decidir compras pela intuição. O resultado é estoque
parado e capital imobilizado em peças que já perderam procura. Relatórios profissionais de
tendência são caros e não conversam com o estoque de cada loja.

## A solução

Um assistente que responde perguntas de compra, como *"vale repor camisa de linho?"*, cruzando
tendências de busca reais com o estoque da loja e explicando o motivo da recomendação.

O sistema usa **RAG (Retrieval-Augmented Generation)**: antes de o modelo de linguagem responder,
uma busca recupera as tendências mais parecidas com a pergunta numa base calibrada com dados do
**Google Trends**. A resposta sai sempre no mesmo formato:

| Campo | O que traz |
| :--- | :--- |
| Diagnóstico | o que os dados de busca mostram sobre a peça |
| Ação recomendada | reforçar, repor com moderação, manter, testar lote, reduzir, evitar... |
| Nível de risco | Alto, Moderado ou Baixo, calculado pelos dados (não pelo LLM) |
| Justificativa | por que essa ação, considerando tendência e estoque |
| Fontes | as tendências usadas para responder |

O risco de cada tendência vem de regras fixas sobre o Google Trends:

| Risco | Regra |
| :--- | :--- |
| **Alto** | interesse caiu 15% ou mais em 12 meses (ou a maioria das semanas recentes não teve nenhuma busca) |
| **Baixo** | interesse subiu 10% ou mais em 12 meses, com baixa volatilidade |
| **Moderado** | demais casos |

Se o LLM contradisser o risco calculado (por exemplo, recomendar compra com risco Alto), uma
checagem de coerência corrige a resposta. Sem chave do Gemini, ou se a API falhar, regras locais
montam a recomendação.

---

## Fluxos de negócio

### 1. Consulta de compra (fluxo principal)

```mermaid
flowchart LR
    A[Lojista faz uma pergunta<br/>e escolhe um produto] --> B[Busca híbrida<br/>vetorial + BM25<br/>top-3 tendências]
    B --> C[Lê o estoque<br/>do produto]
    C --> D[Gemini gera<br/>a recomendação]
    D --> E[Checagem de<br/>coerência com o risco]
    E --> F[Recomendação com ação,<br/>risco, justificativa e fontes]
    F --> G[(Histórico de<br/>recomendações)]
```

### 2. Atualização semanal das tendências

```mermaid
flowchart LR
    A[Toda segunda, 06h<br/>GitHub Actions aciona a VM] --> B[VM coleta o interesse de busca<br/>no Brasil, 53 termos, 5 anos]
    B --> C[Pré-processamento:<br/>variação, volatilidade<br/>e sazonalidade]
    C --> D[Score e risco<br/>de cada tendência]
    D --> E[CI + deploy<br/>em homologação]
    E --> F[Produção após<br/>merge na main]
```

### 3. Demais fluxos

| Fluxo | Quem | O que acontece |
| :--- | :--- | :--- |
| Cadastro de produto | Lojista | O produto entra no estoque e é vinculado automaticamente à tendência mais parecida da mesma categoria, que define o score dele. |
| Análise de produto | Lojista | A IA avalia um produto específico do estoque frente à tendência vinculada. |
| Painel e briefing | Lojista | KPIs de estoque e tendências, e um briefing executivo gerado pela IA. |
| Descoberta de tendências | Lojista | A IA sugere novas tendências para um tema. Elas ficam marcadas como "Sugestão de LLM (não verificada)", aparecem com aviso na tela e não são usadas para vincular produtos. |
| Gestão de acesso | Administrador | Cadastra usuários, define perfis (`usuario` ou `admin`), desativa contas e redefine senhas. |

---

## Stack

| Camada | Tecnologia | Uso no projeto |
| :--- | :--- | :--- |
| Frontend | React 19, Vite, lucide-react | Interface do painel, consultor RAG, produtos, tendências e usuários |
| Servidor web | Nginx | Serve o frontend em produção |
| Backend / API | FastAPI (Python 3.11), Pydantic, SQLAlchemy | Rotas REST, validação e acesso a dados |
| IA generativa | Google Gemini via LangChain | Gera diagnóstico, ação e justificativa |
| Recuperação | `paraphrase-multilingual-MiniLM-L12-v2` (ONNX), BM25, Reciprocal Rank Fusion | Busca híbrida das tendências mais parecidas com a pergunta |
| Banco vetorial | ChromaDB | Embeddings das tendências |
| Banco relacional | PostgreSQL 16, Alembic | Produtos, tendências, recomendações e usuários; migrations versionadas |
| Dados | Google Trends (pytrends) | Coleta semanal do interesse de busca no Brasil |
| Segurança | JWT, bcrypt, slowapi, CORS, Caddy | Login com perfis, senhas com hash, limite de requisições, HTTPS |
| Infraestrutura | Docker Compose, Azure VM, GitHub Container Registry | Produção e homologação separadas na mesma VM |
| CI/CD | GitHub Actions | Lint, testes, análise estática, imagens e deploy sem SSH |
| Qualidade | Ruff, Oxlint, Pytest, Playwright, SonarCloud | Lint, testes automatizados e de interface, análise estática |
| Observabilidade | Prometheus, Grafana | Métricas da API, painéis e alertas |

---

## Navegação

| Página | Descrição |
| :--- | :--- |
| [Requisitos](Requisitos) | Perfis, requisitos funcionais e não funcionais, regras de negócio e fora do escopo |
| [Histórias de Usuário](Historias-de-Usuario) | Histórias com critérios de aceite, ligadas aos requisitos |
| [Casos de Uso](Casos-de-Uso) | Atores, diagrama e fluxos principais e alternativos |
| [Design System](Design-System) | Cores, tipografia, botões, componentes e telas |
| [Rastreabilidade RFC](Rastreabilidade-RFC) | O que a proposta (RFC) previa, o que foi implementado e o que mudou |
| [Arquitetura](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/WIKI_ARQUITETURA.md) | Modelo C4 (contexto, containers e componentes) e pipeline do RAG |
| [Modelo de Dados](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/WIKI_ARQUITETURA.md#3-modelo-de-dados-relacional-der) | Diagrama entidade-relacionamento das tabelas |
| [Motor de Regras](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina#como-a-recomendação-é-montada) | Passo a passo de como a recomendação é montada |
| [API](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/apps/backend/main.py) | Rotas da API (Swagger em `http://localhost:8000/docs` ao rodar localmente) |
| [Base de Tendências](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/apps/backend/data/README.md) | Origem e estrutura dos dados do Google Trends |
| [Avaliação do RAG](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/avaliacao_rag.md) | 105 perguntas, métricas de recuperação e comparação com e sem RAG |
| [Limitações](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/limitacoes.md) | Limitações conhecidas e como foram tratadas |
| [Segurança e LGPD](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/conformidade_lgpd_etica.md) | LGPD, ética, vieses e uso de IA no desenvolvimento |
| [Login e Usuários](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina#login-e-usuários) | Perfis de acesso, JWT e gestão de usuários |
| [Decisões Técnicas](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/tree/main/docs/adr) | ADR 0001: hospedagem em nuvem e deploy · ADR 0002: coleta do Google Trends na VM |
| [Como Rodar](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina#rodando-localmente) | Ambiente local com Python e Node, ou tudo com Docker |
| [Deploy](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina#deploy) | Azure VM, GHCR e GitHub Actions |
| [Backup e Restauração](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina#backup-e-restauração) | Backup diário do PostgreSQL e como restaurar |
| [Qualidade e Testes](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina#testes) | Testes automatizados, de interface e lint |
| [Observabilidade](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/observabilidade.md) | Métricas, painéis do Grafana e alertas |
