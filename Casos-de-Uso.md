# Casos de Uso

## Atores

| Ator | Tipo | Descrição |
| :--- | :--- | :--- |
| Lojista | Pessoa (perfil `usuario`) | Quem decide as compras da loja |
| Administrador | Pessoa (perfil `admin`) | Lojista que também gerencia o acesso ao sistema |
| Agendador | Sistema (GitHub Actions + VM) | Dispara a coleta semanal do Google Trends, que roda na VM ([ADR 0002](https://github.com/koerichanna/tcc-rag-tendencia-moda-masculina/blob/main/docs/adr/0002-coleta-do-google-trends-na-vm.md)) |
| Google Gemini | Sistema externo | Gera o texto das recomendações, análises e sugestões |
| Google Trends | Sistema externo | Fonte do interesse de busca |

## Diagrama

```mermaid
flowchart LR
    L([Lojista])
    A([Administrador])
    S([Agendador<br/>GitHub Actions + VM])
    G[[Google Gemini]]
    T[[Google Trends]]

    subgraph Sistema["Moda Inteligente"]
        UC01((UC01 Entrar no sistema))
        UC02((UC02 Consultar<br/>recomendação de compra))
        UC03((UC03 Cadastrar produto))
        UC04((UC04 Avaliar produto com IA))
        UC05((UC05 Ver painel e<br/>gerar briefing))
        UC06((UC06 Consultar tendências))
        UC07((UC07 Descobrir<br/>tendências com IA))
        UC08((UC08 Trocar a própria senha))
        UC09((UC09 Gerenciar usuários))
        UC10((UC10 Atualizar tendências))
    end

    L --- UC01 & UC02 & UC03 & UC04 & UC05 & UC06 & UC07 & UC08
    A --- UC09
    A -.->|herda tudo do Lojista| L
    S --- UC10
    UC02 & UC04 & UC05 & UC07 --- G
    UC10 --- T
```

---

## Descrição dos principais casos de uso

### UC02 Consultar recomendação de compra

| | |
| :--- | :--- |
| **Ator** | Lojista |
| **Pré-condições** | Usuário logado. Base de tendências indexada. |
| **Pós-condições** | Recomendação exibida e gravada no histórico. |

**Fluxo principal**

1. O lojista abre a aba **Consultor RAG com IA**.
2. Digita a pergunta (ou escolhe uma pergunta sugerida) e, se quiser, filtra a categoria e escolhe um produto do estoque.
3. O sistema recupera as 3 tendências mais parecidas com a pergunta por busca híbrida.
4. Se um produto foi escolhido, o sistema lê o estoque dele e coloca a tendência vinculada ao produto em primeiro lugar.
5. O sistema envia tendências, estoque e risco calculado ao Gemini.
6. O sistema confere se a ação proposta respeita o risco.
7. O sistema exibe diagnóstico, ação, risco, justificativa e fontes, e grava a recomendação.

**Fluxos alternativos**

- **6a. Resposta contraditória:** o LLM recomendou compra com risco Alto, ou liquidar com risco Baixo. O sistema corrige a ação e mostra um aviso de ajuste.
- **5a. Gemini indisponível ou sem chave:** a recomendação é montada por regras locais a partir do score, do risco e do estoque.
- **2a. Pergunta inválida:** menos de 5 ou mais de 500 caracteres. A API recusa e a tela mostra o erro.
- **Limite excedido:** mais de 10 consultas por minuto do mesmo IP. A API responde 429 e pede para aguardar.

---

### UC03 Cadastrar produto

| | |
| :--- | :--- |
| **Ator** | Lojista |
| **Pré-condições** | Usuário logado. |
| **Pós-condições** | Produto gravado e vinculado a uma tendência. |

**Fluxo principal**

1. O lojista abre a aba **Estoque & Avaliação IA** e escolhe cadastrar produto.
2. Informa nome, categoria, preço médio, custo, quantidade em estoque e estoque mínimo.
3. O sistema valida os dados.
4. O sistema procura a tendência real mais parecida da mesma categoria e copia o score dela para o produto.
5. O produto aparece na lista do estoque.

**Fluxos alternativos**

- **3a. Dados inválidos:** nome curto demais, valor negativo ou fora da faixa. O cadastro é recusado com a mensagem do erro.

---

### UC07 Descobrir tendências com IA

| | |
| :--- | :--- |
| **Ator** | Lojista |
| **Pré-condições** | Usuário logado. Chave do Gemini configurada. |
| **Pós-condições** | Novas tendências gravadas como "Sugestão de LLM (não verificada)". |

**Fluxo principal**

1. Na aba **Tendências & Descoberta IA**, o lojista informa um tema (ex.: moda masculina 2027).
2. O sistema pede ao Gemini tendências novas para o tema.
3. O sistema grava as sugestões com a fonte "Sugestão de LLM (não verificada)".
4. As sugestões aparecem na lista com aviso de que não vêm de dados reais.

**Fluxos alternativos**

- **2a. Gemini indisponível:** a API responde 503 e a tela mostra o erro. Nada é gravado.
- **Limite excedido:** mais de 3 pedidos por minuto. A API responde 429.

---

### UC09 Gerenciar usuários

| | |
| :--- | :--- |
| **Ator** | Administrador |
| **Pré-condições** | Usuário logado com perfil `admin`. |
| **Pós-condições** | Conta criada, alterada ou excluída. |

**Fluxo principal**

1. O administrador abre a aba **Usuários**.
2. Cadastra um login com senha inicial e perfil, ou escolhe uma conta existente.
3. Altera o perfil, desativa ou reativa, redefine a senha ou exclui a conta.

**Fluxos alternativos**

- **2a. Nome já existe:** o cadastro é recusado.
- **3a. Ação na própria conta:** rebaixar, desativar ou excluir a si mesmo é recusado.
- **3b. Conta desativada em uso:** o usuário desativado perde o acesso na próxima requisição.
- **Perfil `usuario`:** a aba não aparece e a API responde 403.

---

### UC10 Atualizar tendências

| | |
| :--- | :--- |
| **Ator** | Agendador (GitHub Actions + VM) |
| **Disparo** | Toda segunda-feira às 06h (horário de Brasília) ou manualmente |
| **Pós-condições** | Score e risco recalculados e publicados em homologação. |

**Fluxo principal**

1. O GitHub Actions aciona a VM (`az vm run-command`, sem SSH), que coleta no Google Trends o interesse de busca semanal no Brasil dos 53 termos. A coleta sai da VM porque o Google recusa os IPs dos runners do GitHub.
2. O pré-processamento calcula variação em 12 meses, volatilidade e sazonalidade.
3. Score e risco de cada tendência são recalculados.
4. Os dados atualizados são gravados na branch `develop`.
5. O pipeline de CI roda os testes e publica em homologação.
6. A produção recebe os dados no próximo merge na `main`.

**Fluxos alternativos**

- **1a. Google Trends recusa ou falha:** cada termo é tentado até 3 vezes, com espera crescente. Se as 3 falharem, a execução termina com erro e a base anterior continua valendo.
