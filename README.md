# 🛒 Análise de Comportamento e Teste A/A/B: App de Produtos Alimentícios

## 🎯 Contexto do Projeto
Como analista de dados de uma startup de produtos alimentícios, o objetivo deste projeto foi investigar o comportamento dos usuários no aplicativo. A análise foi dividida em duas frentes vitais para a receita da empresa:
1. **Análise do Funil de Vendas:** Identificar em qual etapa os usuários estão abandonando o aplicativo antes de finalizar a compra.
2. **Análise de Teste A/A/B:** Avaliar estatisticamente se a alteração das fontes (design) do aplicativo impacta a conversão, garantindo que mudanças visuais não prejudiquem as vendas.

## 🔗 Links Rápidos
* **[Painel do Funil de Vendas (Tableau Public)](https://public.tableau.com/app/profile/marcelo.aragao/viz/Sprint-11_Funil_Vendas/AnlisedeFunil-Startup?publish=yes)**
* **[Apresentação Executiva do Projeto (PDF)](Apresentacao_Executiva_Startup.pdf)**

## 🛠️ Ferramentas e Tecnologias
* **Linguagem:** Python
* **Bibliotecas:** Pandas, Matplotlib, SciPy (Estatística), Math
* **Visualização de Dados:** Tableau (Funil de Conversão)
* **Técnicas Aplicadas:** Limpeza de logs de eventos, Análise de Funil, Testes de Hipóteses (Z-test para proporções), Teste A/A/B e Correção de Múltiplas Comparações.

## 📂 Estrutura do Repositório
* `Apresentacao_Executiva_Startup.pdf`: Relatório final para a diretoria com insights visuais e estatísticos.
* `Sprint-11_Notebook.ipynb`: Motor analítico em Python contendo a exploração dos logs e testes estatísticos (Z-test).
* `logs_exp_us.csv`: Base de dados bruta (logs de eventos dos usuários).
* `funnel_tableau.csv`: Base tratada exportada para a construção do painel no Tableau.
* `requirements.txt`: Dependências do projeto (pandas, matplotlib, scipy).

## 💡 Principais Insights
1. **O Gargalo do Funil:** A maior perda de usuários (38%) ocorre logo na transição da Tela Principal (`MainScreenAppear`) para a Tela de Ofertas (`OffersScreenAppear`). Isso indica um problema de engajamento primário (o usuário abre o app, mas não se interessa em ver os produtos).
2. **Retenção Forte no Fundo do Funil:** Dos usuários que chegam ao carrinho de compras, a grande maioria conclui o pagamento com sucesso, provando que o checkout do app é eficiente.
3. **Teste A/A/B (Design):** O teste Z de proporções revelou que não há diferença estatisticamente significativa no comportamento entre o grupo que usou as fontes antigas e o grupo com as fontes novas. Nenhuma das etapas do funil sofreu alteração de conversão.

## 🚀 Veredito e Recomendação
* **Sobre o Design:** A mudança das fontes está liberada. Como o teste provou ser estatisticamente neutro, a equipe de design pode implementar a nova tipografia sem risco de prejudicar as vendas.
* **Plano de Ação para Receita:** Os esforços de Produto e Marketing devem ser 100% redirecionados para a Tela Inicial. É urgente criar incentivos (como banners promocionais ou gatilhos mentais) para fazer o usuário clicar na tela de ofertas, curando o vazamento de 38% logo no início da jornada.

---
*Desenvolvido por Marcelo - Analista de Dados*
