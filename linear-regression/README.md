# GUIA PRÁTICO: Análise de Regressão Linear Múltipla
> **Objetivo**: Guia passo a passo para construir uma análise completa de regressão linear múltipla, do carregamento dos dados até a predição final.

---

## VISÃO GERAL DO FLUXO

1.  Preparacao
    - python imports
    - import database
2.  Analise descritiva dos dados
3.  Limpeza dos dados (opcional)
    - remover dados muito diferentes
    - remover valores invalidos
4.  Analise das Correlacoes
5.  Analise de multicolinealidade
6.  Modelos iniciais (somente variaveis quantitativas)
    - modelos usando as variaveis com as melhores correlacoes com a variavel resposta
    - modelos com todas e com poucas (ou uma) variavel explicativa
7.  Modelos aditivos (adicionando variaveis qualitativas)
8.  - com as informacoes obtidas, usar as variaveis categorias que forem relevantes
9.  Modelos multiplicativos (opcional)
    - se houver sinal de relacoes multiplicativas, adicionar elas nos modelos
10. Selecao de modelo
11. Analise de residuos
    - caso a analise seja negativa, podemos voltar e mudar o modelo
12. Melhorias (opcional)
    -  transformacoes para melhorar o modelo
14. Verificacao de ajuste
15. Modelo final


## Preparacao

