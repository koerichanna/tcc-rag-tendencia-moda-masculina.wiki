# Design System

Padrões visuais do frontend (`apps/frontend/src/index.css` e `apps/frontend/src/App.css`). A interface é em
React 19 com CSS próprio, sem biblioteca de componentes; os ícones são do **lucide-react**.

## Princípios

- **Azul para agir, cor de risco para decidir.** O azul marca ações e navegação; verde, amarelo e
  vermelho ficam reservados para o nível de risco, que é a informação mais importante da tela.
- **IA sempre identificada.** Botões e cartões de IA usam tons de índigo e violeta, para o lojista
  saber quando o conteúdo vem da IA.
- **Explicação junto da resposta.** Justificativa, fontes e avisos de ajuste aparecem no mesmo
  cartão da recomendação.

## Cores

Tokens definidos em `:root` (`index.css`):

| Papel | Token | Valor |
| :--- | :--- | :--- |
| Ação primária, links, aba ativa | `--primary` | `#2563eb` |
| Ação primária (hover) | `--primary-hover` | `#1d4ed8` |
| Texto principal | `--text-main` / `--secondary` | `#0f172a` |
| Texto secundário | `--text-muted` | `#64748b` |
| Fundo da aplicação | `--background` | `#f8fafc` |
| Fundo de cartões e cabeçalho | `--surface` | `#ffffff` |
| Bordas | `--border` | `#e2e8f0` |
| Sucesso | `--success` / `--success-bg` | `#10b981` / `#ecfdf5` |
| Atenção | `--warning` / `--warning-bg` | `#f59e0b` / `#fffbeb` |
| Erro | `--danger` / `--danger-bg` | `#ef4444` / `#fef2f2` |

### Degradês

| Uso | Valor |
| :--- | :--- |
| Botão primário (Entrar, Analisar decisão) | `#1e40af` → `#2563eb` (135°) |
| Ícone da marca | `#1e3a8a` → `#3b82f6` (135°) |
| Botões de IA | `#4f46e5` → `#7c3aed` (135°) |
| Cartão do briefing executivo | `#1e1b4b` → `#312e81` (135°), texto branco |
| Fundo da tela de login | `#eff6ff` → `#f8fafc` → `#eef2ff` (160°) |

### Nível de risco

| Risco | Fundo | Texto | Classe |
| :--- | :--- | :--- | :--- |
| Baixo | `#ecfdf5` | `#059669` | `.badge-risk-baixo` |
| Moderado | `#fffbeb` | `#d97706` | `.badge-risk-moderado` |
| Alto | `#fef2f2` | `#dc2626` | `.badge-risk-alto` |

## Tipografia

Fonte do sistema operacional, sem download de fontes externas:
`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif`.

| Uso | Tamanho | Peso |
| :--- | :--- | :--- |
| Botão primário | 0,95rem | 600 |
| Abas | 0,9rem | 500 (ativa em azul com sublinhado) |
| Perguntas sugeridas | 0,825rem | normal |
| Aviso de ajuste | 0,8rem | normal |
| Botões de ação em tabelas | 0,78rem | 600 |
| Badges | 0,75rem | 600 |

## Forma

| Elemento | Raio da borda |
| :--- | :--- |
| Badges, botões de ação, perguntas sugeridas | 6px |
| Botões e avisos | 8px |
| Cartões de KPI e modais | 12px |
| Cartão de login | 16px |

Cartões usam fundo branco, borda `--border` e sombra leve (`0 1px 3px rgba(0,0,0,0.05)`).

## Botões

| Classe | Aparência | Uso |
| :--- | :--- | :--- |
| `.btn-primary` | Degradê azul, texto branco, largura total | Ação principal do formulário (Entrar, Analisar decisão com IA, cadastrar usuário) |
| `.btn-confirmar` | Azul sólido, texto branco | Confirmar em modais |
| `.btn-ia` | Degradê violeta, texto branco | Ações de IA nas abas de estoque (avaliar produto) e de tendências (descobrir tendências) |
| `.btn-secundario` | Cinza claro (`#f1f5f9`), texto `#475569` | Cancelar, fechar |
| `.btn-cabecalho` | Cinza claro | Atualizar, trocar senha e sair, no cabeçalho |
| `.btn-acao` | Cinza claro, pequeno | Ações por linha na tabela de usuários |
| `.btn-exemplo` | Fundo `#f8fafc` com borda | Perguntas sugeridas no consultor |

Botões desabilitados ficam com opacidade reduzida e cursor de bloqueio.

## Componentes

Os caminhos da tabela são relativos a `apps/frontend/src/`.

| Componente | Arquivo | Uso |
| :--- | :--- | :--- |
| `Header` | `components/Header.jsx` | Marca, situação da API e ações do usuário |
| `Tabs` | `components/Tabs.jsx` | Navegação entre as abas; a aba **Usuários** só aparece para `admin` |
| `RiscoBadge` | `components/RiscoBadge.jsx` | Selo colorido do nível de risco |
| `AvisoAjuste` | `components/AvisoAjuste.jsx` | Aviso amarelo quando o sistema corrigiu a resposta do LLM |
| `Modal` | `components/Modal.jsx` | Janelas de cadastro e de resultado, com `role="dialog"` |
| `SelectCategoria` | `components/SelectCategoria.jsx` | Seletor das categorias fechadas |
| `TrocarSenhaModal` | `components/TrocarSenhaModal.jsx` | Troca da própria senha |
| `KpiGrid` | `components/dashboard/KpiGrid.jsx` | Cartões de indicadores do painel |
| `DistribuicaoRisco` | `components/dashboard/DistribuicaoRisco.jsx` | Distribuição das tendências por risco |
| `TopTendencias` | `components/dashboard/TopTendencias.jsx` | Principais tendências |
| `HistoricoRecomendacoes` | `components/dashboard/HistoricoRecomendacoes.jsx` | Últimas recomendações |
| `BriefingCard` | `components/dashboard/BriefingCard.jsx` | Briefing executivo gerado pela IA |

## Telas

| Aba | Ícone (lucide) | Conteúdo |
| :--- | :--- | :--- |
| Visão Geral & Briefing IA | `BarChart3` | KPIs, distribuição de risco, principais tendências, histórico e briefing |
| Consultor RAG com IA | `Brain` | Pergunta, perguntas sugeridas, filtros e cartão da recomendação |
| Tendências & Descoberta IA | `TrendingUp` | Lista de tendências e geração de sugestões pela IA |
| Estoque & Avaliação IA | `Package` | Lista de produtos, cadastro e avaliação com IA |
| Usuários (só `admin`) | `Users` | Gestão de contas e perfis |

## Responsividade e acessibilidade

- Pontos de quebra em 960px, 900px e 760px: grades e tabelas passam para uma coluna em telas menores.
- Abas com `role="tablist"`, modais com `role="dialog"` e `aria-modal`, aviso de ajuste com `role="note"` e erros de login com `role="alert"`.
- Campos de login com `autocomplete` para gerenciadores de senha.
