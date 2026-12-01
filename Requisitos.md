# Requisitos

Requisitos do Moda Inteligente como estão implementados no código da branch `main`. A coluna
**Onde** aponta o arquivo que atende cada um. Arquivos `.py` e pastas como `pipeline/`, `migrations/`
e `tests/` ficam em `apps/backend/`; arquivos `.jsx` ficam em `apps/frontend/src/`.

## Perfis de usuário

| Perfil | Quem é | O que pode fazer |
| :--- | :--- | :--- |
| `usuario` | Lojista ou responsável pelas compras | Usar o painel, o consultor RAG, as tendências e o estoque; cadastrar produtos e tendências; usar as ações de IA; trocar a própria senha |
| `admin` | Dono da loja ou quem administra o sistema | Tudo o que o `usuario` faz e, além disso, gerenciar usuários na aba **Usuários** |

Não existe cadastro aberto: o primeiro administrador é criado pelo terminal (`criar_usuario.py`)
e os demais usuários são criados por ele.

---

## Requisitos funcionais

### Acesso

| ID | Requisito | Onde |
| :--- | :--- | :--- |
| RF01 | O sistema deve exigir login com nome de usuário e senha para qualquer funcionalidade; sem login só aparece a tela de entrada. | `auth.py`, `Login.jsx` |
| RF02 | O sistema deve manter a sessão por 8 horas com token JWT, guardado só enquanto a aba estiver aberta. | `auth.py`, `useSessao.js` |
| RF03 | O sistema deve permitir que o usuário troque a própria senha informando a senha atual. | `usuarios.py`, `TrocarSenhaModal.jsx` |
| RF04 | O sistema deve permitir que o administrador cadastre usuários, altere o perfil, desative, reative, redefina a senha e exclua contas. | `usuarios.py`, `Usuarios.jsx` |
| RF05 | O sistema deve impedir que o administrador rebaixe, desative ou exclua a própria conta, para sempre restar um admin ativo. | `usuarios.py` |
| RF06 | O sistema deve cortar o acesso de um usuário desativado imediatamente, mesmo que ele já esteja logado. | `auth.py` |

### Estoque e tendências

| ID | Requisito | Onde |
| :--- | :--- | :--- |
| RF07 | O sistema deve permitir cadastrar produtos com nome, categoria, preço médio, custo de aquisição, quantidade em estoque e estoque mínimo. | `main.py`, `Produtos.jsx` |
| RF08 | O sistema deve vincular cada produto, ao ser cadastrado, à tendência mais parecida da mesma categoria e usar o score dela como score do produto. | `vinculo.py` |
| RF09 | O sistema deve listar as tendências com termo, categoria, score, risco, sazonalidade e fonte, com filtro por categoria. | `main.py`, `Tendencias.jsx` |
| RF10 | O sistema deve permitir cadastrar tendências manualmente. | `main.py` |

### Inteligência artificial

| ID | Requisito | Onde |
| :--- | :--- | :--- |
| RF11 | O sistema deve responder perguntas de compra em linguagem natural, opcionalmente filtradas por categoria e ligadas a um produto do estoque. | `rag_engine.py`, `ConsultorRag.jsx` |
| RF12 | O sistema deve recuperar as 3 tendências mais parecidas com a pergunta por busca híbrida (vetorial + BM25). | `busca.py`, `vector_db.py` |
| RF13 | A resposta deve trazer diagnóstico, ação recomendada, nível de risco, justificativa e as fontes consultadas. | `rag_engine.py`, `schemas.py` |
| RF14 | O sistema deve corrigir respostas do LLM que contradigam o risco calculado e avisar o usuário quando isso acontecer. | `coerencia.py`, `AvisoAjuste.jsx` |
| RF15 | O sistema deve montar a recomendação por regras locais quando o LLM não estiver configurado ou falhar. | `rag_engine.py` |
| RF16 | O sistema deve gravar cada recomendação no histórico e exibi-lo no painel. | `main.py`, `HistoricoRecomendacoes.jsx` |
| RF17 | O sistema deve avaliar com IA um produto específico do estoque frente à tendência vinculada a ele. | `rag_engine.py`, `Produtos.jsx` |
| RF18 | O sistema deve gerar um briefing executivo com IA a partir das tendências e do estoque. | `rag_engine.py`, `BriefingCard.jsx` |
| RF19 | O sistema deve sugerir novas tendências com IA para um tema, gravando-as como "Sugestão de LLM (não verificada)". | `rag_engine.py`, `Tendencias.jsx` |

### Painel e dados

| ID | Requisito | Onde |
| :--- | :--- | :--- |
| RF20 | O painel deve mostrar total de produtos, tendências e recomendações, produtos com estoque crítico (quantidade menor ou igual ao estoque mínimo), distribuição de risco e principais tendências. | `main.py`, `KpiGrid.jsx`, `DistribuicaoRisco.jsx`, `TopTendencias.jsx` |
| RF21 | O sistema deve coletar toda semana o interesse de busca do Google Trends no Brasil e recalcular score e risco das tendências. | `pipeline/`, `.github/workflows/atualizar-trends.yml` |

---

## Requisitos não funcionais

| ID | Categoria | Requisito | Onde |
| :--- | :--- | :--- | :--- |
| RNF01 | Segurança | Senhas com 10 a 72 caracteres, salvas com hash bcrypt. | `auth.py`, `schemas.py` |
| RNF02 | Segurança | Limite de requisições por IP: 5/min no login, 10/min nas rotas de IA e 3/min na geração de tendências; acima disso a API responde 429. | `limites.py` |
| RNF03 | Segurança | Acesso só por HTTPS (Caddy), com CORS restrito e segredos em variáveis de ambiente; em produção a API não sobe sem `JWT_SECRET`. | `deploy/caddy/`, `main.py`, `auth.py` |
| RNF04 | Privacidade | Nenhum dado pessoal de clientes finais é coletado; os únicos dados pessoais são os nomes de usuário do sistema. | [LGPD](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/conformidade_lgpd_etica.md) |
| RNF05 | Validação | Todas as entradas validadas na API (tamanho de textos, faixas de preço, quantidade e score, categorias fechadas). | `schemas.py` |
| RNF06 | Explicabilidade | Toda recomendação mostra a justificativa e as tendências usadas como fonte. | `rag_engine.py` |
| RNF07 | Disponibilidade | Healthcheck em `/health`; alertas quando a API cai, a taxa de erros sobe ou o LLM falha ou fica lento. | `observability/alertas.yml` |
| RNF08 | Observabilidade | Métricas da API expostas ao Prometheus, painéis no Grafana e tempo de cada requisição no cabeçalho `X-Response-Time-Ms`. | `metricas.py`, `observability/` |
| RNF09 | Manutenibilidade | Schema do banco versionado com Alembic; um teste falha se um model mudar sem migration. | `migrations/`, `tests/test_migrations.py` |
| RNF10 | Qualidade | Lint (Ruff e Oxlint), testes automatizados, testes de interface (Playwright) e SonarCloud no pipeline. | `.github/workflows/ci.yml` |
| RNF11 | Qualidade do RAG | A recuperação é avaliada com 105 perguntas; o teste falha se ela piorar. | `tests/test_rag_evaluation.py` |
| RNF12 | Implantação | Contêineres Docker; homologação (`develop`) e produção (`main`) separadas; deploy automático sem SSH. | `deploy/docker-compose.prod.yml`, `deploy/scripts/` |
| RNF13 | Recuperação | Backup diário do PostgreSQL e antes de cada deploy, com 7 dias de retenção. | `deploy/scripts/backup.sh` |

---

## Regras de negócio

| ID | Regra | Onde |
| :--- | :--- | :--- |
| RN01 | Risco **Alto**: interesse de busca caiu 15% ou mais em 12 meses, ou metade ou mais das semanas dos últimos 2 anos não tiveram nenhuma busca (dados esparsos). | `pipeline/preprocessamento.py` |
| RN02 | Risco **Baixo**: interesse subiu 10% ou mais em 12 meses, com volatilidade (coeficiente de variação das últimas 52 semanas) abaixo de 0,35. | `pipeline/preprocessamento.py` |
| RN03 | Risco **Moderado**: todos os demais casos. | `pipeline/preprocessamento.py` |
| RN04 | Score da tendência: metade pelo interesse atual, metade pela direção da tendência (50 = estável). | `pipeline/preprocessamento.py` |
| RN05 | Com risco Alto, o sistema não pode recomendar compra (aumentar, reforçar, apostar). | `coerencia.py` |
| RN06 | Com risco Baixo, o sistema não pode recomendar liquidar nem evitar a tendência. | `coerencia.py` |
| RN07 | Com risco Moderado, a ação depende do estoque da loja (testar lote, manter ou repor com moderação). | `rag_engine.py` |
| RN08 | Estoque crítico: quantidade em estoque menor ou igual ao estoque mínimo. | `main.py` |
| RN09 | Tendências sugeridas pelo LLM não são usadas para vincular produtos e não são alteradas pela coleta semanal. | `vinculo.py`, `ingestion.py` |
| RN10 | Categorias fechadas: Camisas, Calças, Camisetas, Calçados, Bermudas e Jaquetas (tendências também aceitam Geral). | `schemas.py` |

---

## Fora do escopo

- Integração com sistemas de PDV ou ERP: o estoque é cadastrado no próprio sistema.
- Dados de venda: o sistema usa interesse de busca, que não é o mesmo que venda (ver [Limitações](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/limitacoes.md)).
- Moda feminina e mercados fora do Brasil.
- Cadastro aberto de usuários e recuperação de senha por e-mail.
