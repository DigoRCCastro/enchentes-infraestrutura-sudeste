# Investimento em infraestrutura e enchentes no Sudeste

**Pergunta:** municípios que investem menos em infraestrutura urbana têm mais enchentes, considerando a chuva?

**Resposta curta:** os dados apontam nessa direção, mas não comprovam. O que mais pesou no risco foi o relevo e o tamanho da cidade.

## Resultados

![Fatores de risco](fatores_de_risco.png)

- **Investimento por habitante:** associado a menos desastres (razão de chances 0,90), mas sem confirmação estatística (IC 95%: 0,80 a 1,02).
- **Desnível do terreno (1,40) e população (1,51):** aumentam o risco, comparando cidades do mesmo estado. Nas 585 cidades com pluviômetro, controlando também a chuva, nenhum fator se confirmou.
- **Chuva:** 69% dos desastres analisados ocorreram em semanas entre as 10% mais chuvosas do próprio município.
- **Modelo final:** regressão logística, com AUC de 0,70 no teste (IC 95%: 0,65 a 0,76). Encontrou 76% das cidades com desastre; cerca de metade dos alertas foi falsa.

## Dados

1.668 municípios de ES, MG, RJ e SP, de 2023 a 2025. Todas as fontes são públicas.

| Tema | Fonte |
|---|---|
| Investimento municipal | Tesouro Nacional (FINBRA/SICONFI), corrigido pelo IPCA |
| Chuva | CEMADEN, 38,3 milhões de leituras |
| Desastres | Atlas Digital de Desastres no Brasil |
| Favelas | IBGE, Censo 2022 |
| Relevo | OpenTopoData (SRTM) |

## Método

1. Limpeza e união das bases por município e ano.
2. Análise da relação entre chuva, investimento e desastre.
3. Comparação de regressão logística, árvore de decisão, random forest e KNN em 306 experimentos, com validação cruzada e teste separado.
4. Testes de hipótese com correção de Holm. Os quatro modelos empataram, e ficamos com o mais explicável.

## Limitações

- O registro de desastre depende de a prefeitura abrir o protocolo, e isso varia entre os estados.
- Só 585 municípios têm pluviômetro na base.
- Três anos de gasto não medem a infraestrutura acumulada em décadas.
- O modelo foi mal no RJ quando treinado só com os outros estados (AUC 0,56).

## Como abrir

O notebook `enchentes_infraestrutura_sudeste.ipynb` foi feito no Google Colab, em Python (pandas, scikit-learn, SciPy e matplotlib). As bases não estão no repositório, e o tratamento da base de investimento foi feito fora deste notebook. Os resultados da etapa final estão salvos nele.

## Equipe

Projeto da disciplina ENG4040, Projeto Integrado de Ciência de Dados, PUC-Rio (2026).

Beny Wrobel, João Souza, Pedro Antonio Cafasso, Pietro Maiolino e Rodrigo Castro.

Código desenvolvido com apoio de IA.
