# Histórias de Usuário

Cada história indica os [requisitos](Requisitos) que ela cobre. Os critérios de aceite descrevem o
comportamento atual do sistema.

## Acesso

| ID | História | Critérios de aceite | Requisitos |
| :--- | :--- | :--- | :--- |
| US01 | Como lojista, quero entrar com meu usuário e senha para usar o sistema com segurança. | Sem login só aparece a tela de entrada. Usuário inexistente, senha errada e conta desativada recebem a mesma mensagem de erro. Mais de 5 tentativas por minuto do mesmo IP são bloqueadas por um minuto. | RF01, RNF02 |
| US02 | Como lojista, quero continuar logado durante o expediente sem digitar a senha a toda hora. | A sessão vale por 8 horas. Fechar a aba encerra a sessão. Quando o token expira, o sistema volta para a tela de login. | RF02 |
| US03 | Como lojista, quero trocar minha senha quando quiser. | É preciso informar a senha atual. A nova senha tem de 10 a 72 caracteres. | RF03, RNF01 |
| US04 | Como administrador, quero cadastrar as pessoas da loja e definir o perfil de cada uma. | O administrador cria logins com perfil `usuario` ou `admin`, troca o perfil, desativa, reativa, redefine a senha e exclui contas. Nomes de usuário repetidos são recusados. Só o perfil `admin` vê a aba **Usuários**. | RF04 |
| US05 | Como administrador, quero tirar o acesso de alguém na hora, sem esperar a sessão dessa pessoa expirar. | Ao desativar uma conta, a próxima requisição daquele usuário já é recusada, mesmo com o token ainda válido. | RF06 |
| US06 | Como administrador, não quero correr o risco de a loja ficar sem nenhum administrador. | O administrador não consegue rebaixar, desativar nem excluir a própria conta. | RF05 |

## Estoque e tendências

| ID | História | Critérios de aceite | Requisitos |
| :--- | :--- | :--- | :--- |
| US07 | Como lojista, quero cadastrar os produtos da minha loja para que as recomendações considerem o meu estoque. | O produto exige nome (2 a 200 caracteres), categoria e preço médio; estoque e estoque mínimo são opcionais (padrão 0 e 5). Valores negativos ou fora da faixa são recusados. | RF07, RNF05 |
| US08 | Como lojista, quero saber se um produto do meu estoque está em alta ou em baixa sem precisar pesquisar. | Ao cadastrar, o produto é ligado à tendência real mais parecida da mesma categoria e recebe o score dela. Tendências sugeridas pela IA não entram nesse vínculo. | RF08, RN09 |
| US09 | Como lojista, quero ver as tendências do momento com o risco de cada uma. | A aba de tendências lista termo, categoria, score, risco, sazonalidade e fonte, e pode ser filtrada por categoria. O risco aparece com cor (verde Baixo, amarelo Moderado, vermelho Alto). | RF09, RN01 a RN03 |
| US10 | Como lojista, quero que as tendências se atualizem sozinhas. | Toda segunda-feira às 06h os dados do Google Trends são coletados e o score e o risco são recalculados, sem ação manual. | RF21 |

## Consultor de compras (RAG)

| ID | História | Critérios de aceite | Requisitos |
| :--- | :--- | :--- | :--- |
| US11 | Como lojista, quero perguntar em linguagem natural se vale a pena comprar uma peça. | A pergunta tem de 5 a 500 caracteres e pode ser filtrada por categoria. A resposta traz diagnóstico, ação recomendada, nível de risco, justificativa e fontes. | RF11, RF12, RF13 |
| US12 | Como lojista, quero que a resposta leve em conta o estoque do produto que já tenho. | Ao escolher um produto, o estoque atual e o mínimo entram no contexto e a tendência vinculada ao produto vira a primeira fonte. | RF11 |
| US13 | Como lojista, quero confiar que a IA não vai me mandar comprar algo em queda. | Se o LLM recomendar compra com risco Alto, ou liquidar com risco Baixo, o sistema corrige a ação e mostra um aviso explicando o ajuste. | RF14, RN05, RN06 |
| US14 | Como lojista, quero receber uma recomendação mesmo se a IA estiver fora do ar. | Sem chave do Gemini, ou se a API falhar, a recomendação é montada por regras locais a partir do score, do risco e do estoque. | RF15 |
| US15 | Como lojista, quero rever as recomendações que já recebi. | Cada consulta é gravada e o painel mostra o histórico de recomendações. | RF16 |

## Painel e ações de IA

| ID | História | Critérios de aceite | Requisitos |
| :--- | :--- | :--- | :--- |
| US16 | Como lojista, quero ver de relance a situação da loja. | O painel mostra total de produtos, tendências e recomendações, produtos com estoque crítico, distribuição de risco e as principais tendências. | RF20, RN08 |
| US17 | Como lojista, quero um resumo executivo do momento para decidir rápido. | O botão de briefing gera um texto com IA a partir das tendências e do estoque. | RF18 |
| US18 | Como lojista, quero uma avaliação da IA sobre um produto específico do meu estoque. | Na aba de estoque, a ação de avaliar devolve uma análise com ação compatível com o risco da tendência vinculada. | RF17 |
| US19 | Como lojista, quero ideias de tendências novas que ainda não estão na base. | Informado um tema, a IA sugere tendências que ficam gravadas como "Sugestão de LLM (não verificada)" e aparecem com aviso na tela. No máximo 3 pedidos por minuto. | RF19, RNF02 |
