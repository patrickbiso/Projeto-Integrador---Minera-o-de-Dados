# Projeto Integrador de Mineração de Dados — Letterboxd

Projeto da disciplina **Mineração de Dados** - Universidade Estadual de Londrina.
**Integrantes:** Patrick Mendes Bisolato e Heitor Oliveira Nunes

## Pergunta

Com informações do filme disponíveis antes da estreia (gênero, duração, ano, país, idioma, estúdio e elenco), dá para prever se ele vai ficar entre os **20% piores**, os **60% do meio** ou os **20% melhores** em nota média no Letterboxd?

## Base de dados

[Letterboxd (Movies Dataset)](https://www.kaggle.com/datasets/gsimonx37/letterboxd), Kaggle, por gsimonx37: ~940 mil filmes em vários CSVs ligados por `id`, dos quais ~91 mil têm nota média e entram no projeto. O notebook baixa só os CSVs necessários com o `kagglehub` (os pôsteres não são baixados).

## O que foi feito

1. **Preparo:** divisão única treino/teste (80/20) antes de definir o alvo; cortes das classes calculados só no treino; imputação, escala e codificação dentro de pipelines.
2. **Classificação:** regressão logística e random forest ajustadas por validação cruzada (5 dobras), avaliadas por F1 macro, acurácia balanceada e kappa quadrático.
3. **Ablação:** contribuição de cada grupo de atributos; os temas foram retirados por vazamento (são derivados das resenhas).
4. **Seleção e redução:** filter (ANOVA F), embedded (regressão logística L1) e PCA, comparados da mesma forma.
5. **Avaliação final** no conjunto de teste, com matriz de confusão.
6. **Partes escolhidas:** (A) regras de associação com FP-Growth e (B) mineração de texto da sinopse com TF-IDF.

## Principais resultados

| Modelo (teste) | F1 macro | Kappa quadrático |
|---|---|---|
| Chute constante ("medíocre") | 0,248 | 0,000 |
| Random forest, só gênero/duração/ano | 0,558 | 0,509 |
| **Random forest + seleção (30 atributos)** | **0,597** | **0,547** |

- O modelo encontra **78% dos filmes ruins** e **68% dos bons**, e só confunde ruim com bom em **2,1%** dos casos.
- A seleção de atributos melhorou o modelo ao remover as colunas de atores, que eram ruído; o PCA não ajudou.
- Regras de associação: terror americano dos anos 2010 -> ruim (confiança 71%, lift 3,5); documentários e filmes longos -> bom.
- A sinopse acrescenta informação aos metadados (+0,027 de F1), mas sozinha é fraca.

## Como executar

1. Abra `Trabalho_Mineração.ipynb` no [Google Colab](https://colab.research.google.com/) (Arquivo -> Abrir notebook -> GitHub).
2. **Ambiente de execução -> Executar tudo.** A execução completa leva cerca de 40 minutos.

Dependências: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `kagglehub` e `mlxtend`