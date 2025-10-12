# GUIA PRÁTICO: Análise de Regressão Linear Múltipla

> **Objetivo**: Guia passo a passo para construir uma análise completa de regressão linear múltipla, do carregamento dos dados até a predição final.

---

## 📋 VISÃO GERAL DO FLUXO

```
Dados Brutos
    ↓
1. PREPARAÇÃO E EXPLORAÇÃO
    ↓
2. VARIÁVEIS CATEGÓRICAS (transformar em dummies)
    ↓
3. CORRELAÇÕES (entender relações individuais)
    ↓
4. MODELO INICIAL (todas as variáveis)
    ↓
5. MULTICOLINEARIDADE (problemas entre Xs)
    ↓
6. SELEÇÃO DE VARIÁVEIS (simplificar modelo)
    ↓
7. MELHORIAS (interações, polinômios, transformações)
    ↓
8. MODELO FINAL (escolhido e interpretado)
    ↓
9. DIAGNÓSTICO (verificar pressupostos)
    ↓
10. INFLUENTES (observações problemáticas)
    ↓
11. PREDIÇÃO (usar o modelo)
```

---

## 1. PREPARAÇÃO INICIAL

> 📓 **Referência**: Ver células iniciais de qualquer notebook, especialmente `simple_linear_regression.ipynb`

### 1.1 Imports e Configurações
**O que fazer:**
- Importar pandas, numpy, matplotlib, seaborn, scipy, sklearn, statsmodels
- Configurar estilo de gráficos (`plt.style.use('seaborn-v0_8-whitegrid')`)

**Por quê:**
- Ter todas as ferramentas disponíveis desde o início
- Padronizar visualizações

### 1.2 Carregamento dos Dados
**O que fazer:**
- Carregar o dataset (CSV, Excel, etc.)
- Visualizar as primeiras linhas (`df.head()`)
- Ver dimensões do conjunto de dados (`df.shape`)

**Por quê:**
- Confirmar que os dados foram carregados corretamente
- Entender o tamanho da amostra (n) e número de variáveis

### 1.3 Tratamento de Tipos e Formatos
**O que fazer:**
- Verificar tipos de dados (`df.dtypes`, `df.info()`)
- Converter decimais europeus (`,` para `.`) se necessário
- Tratar valores ausentes (visualizar com `df.isnull().sum()`)
- Definir claramente qual é a **variável resposta Y** e quais são as **variáveis explicativas X₁, X₂, ..., Xₖ**

**Por quê:**
- Dados mal formatados causam erros nos cálculos
- Valores ausentes podem invalidar análises
- **Definir Y e Xs é o ponto de partida de toda análise**

---

## 2. ANÁLISE EXPLORATÓRIA DESCRITIVA

> 📓 **Referência**: `simple_linear_regression.ipynb` - seções de carregamento e `df.describe()`

### 2.1 Estatísticas Descritivas
**O que fazer:**
- Calcular médias, medianas, desvios-padrão, min, max (`df.describe()`)
- Verificar amplitude de variação das variáveis

**Por quê:**
- Conhecer a distribuição básica dos dados
- Identificar possíveis problemas (valores extremos, escalas muito diferentes)
- Base para decisões futuras sobre transformações e tratamento de outliers

### 2.2 Visualizações Iniciais
**O que fazer:**
- Histogramas de cada variável
- Boxplots para identificar outliers visuais
- Scatter plots de Y contra cada X

**Por quê:**
- Visualizar distribuições ajuda a identificar assimetrias
- Outliers podem influenciar fortemente o modelo
- Scatter plots mostram padrões de relacionamento (linear, não-linear, etc.)
- Evidências visuais guiam escolhas metodológicas posteriores

---

## 3. TRATAMENTO DE VARIÁVEIS CATEGÓRICAS

> 📓 **Referência**: `categorical_linear_regression.ipynb` - codificação dummy e interpretação

### 3.1 Por Que Fazer ANTES das Correlações?

**Motivo:**
- Variáveis categóricas não podem ser usadas diretamente em regressão linear
- Precisam ser transformadas em variáveis dummy (0 ou 1) **antes** de qualquer análise quantitativa
- As dummies participarão de todas as etapas seguintes (correlação, modelo, seleção, etc.)

### 3.2 Identificação de Variáveis Categóricas

**O que fazer:**
- Verificar tipos de dados: `df.dtypes`
- Identificar colunas com valores qualitativos (texto, categorias)
- Contar número de categorias únicas: `df['variavel'].nunique()`
- Listar categorias: `df['variavel'].value_counts()`

**Por quê:**
- Saber quantas categorias existem (k) define quantas dummies criar (k-1)
- Categorias muito raras podem precisar ser agrupadas
- Entender distribuição entre categorias

**Exemplo:**
- Variável: "Região" com categorias ["Norte", "Sul", "Leste", "Oeste"]
- 4 categorias → criar 3 variáveis dummy

### 3.3 Escolha da Categoria de Referência

**O que fazer:**
- Escolher uma categoria como **referência** (baseline)
- Esta categoria não terá dummy (representada por zeros em todas as outras)
- Critérios para escolha:
  - Categoria mais frequente
  - Categoria de controle/padrão no contexto
  - Facilidade de interpretação

**Por quê:**
- **Evitar multicolinearidade perfeita** (trap das dummies)
- Se criar k dummies para k categorias → modelo não converge
- **Regra k-1**: Para k categorias, criar apenas k-1 dummies

**Exemplo:**
- "Região" com ["Norte", "Sul", "Leste", "Oeste"]
- Escolher "Norte" como referência
- Criar dummies: `dummy_Sul`, `dummy_Leste`, `dummy_Oeste`
- "Norte" é representado por: Sul=0, Leste=0, Oeste=0

### 3.4 Criação de Variáveis Dummy

**O que fazer:**
- **Opção 1 (manual)**: Usar `np.where()` ou `pd.get_dummies(drop_first=True)`
- **Opção 2 (pandas)**: `pd.get_dummies(df, columns=['variavel'], drop_first=True)`
- Nomear dummies de forma clara: `Regiao_Sul`, `Regiao_Leste`, etc.
- Verificar se dummies foram criadas corretamente

**Por quê:**
- `drop_first=True` automaticamente remove primeira categoria (referência)
- Nomes claros facilitam interpretação dos coeficientes
- Verificação evita erros na modelagem

**Cuidado:**
- **NÃO usar Label Encoding** (transformar em 1, 2, 3, 4) - isso assume ordem!
- Categorias são nominais (sem ordem), não ordinais

### 3.5 Interpretação dos Coeficientes das Dummies

**Como interpretar:**
- **Coeficiente de dummy = diferença em relação à categoria de referência**

**Exemplo:**
- Modelo: `Y = 100 + 15*dummy_Sul + 8*dummy_Leste - 5*dummy_Oeste`
- Referência: Norte

**Interpretação:**
- **Norte** (referência): Y médio = 100
- **Sul**: Y médio = 100 + 15 = 115 (15 unidades **maior** que Norte)
- **Leste**: Y médio = 100 + 8 = 108 (8 unidades maior que Norte)
- **Oeste**: Y médio = 100 - 5 = 95 (5 unidades **menor** que Norte)

**Por quê:**
- Facilita comparações entre categorias
- Mostra efeito marginal de cada categoria vs. baseline

### 3.6 Teste de Significância Global da Categórica

**O que fazer:**
- Testar H₀: "todas as dummies da variável categórica são zero juntas"
- Usar **teste F parcial** comparando:
  - Modelo COM todas as dummies da variável
  - Modelo SEM nenhuma dummy da variável

**Por quê:**
- Uma dummy individual pode não ser significativa
- Mas a variável categórica como um todo pode ser importante
- **Testar em conjunto é essencial**

**Interpretação:**
- P-valor < 0.05 → a variável categórica é importante para o modelo
- P-valor > 0.05 → pode remover TODAS as dummies dessa variável

### 3.7 Visualização por Categoria

**O que fazer:**
- Boxplots de Y por categoria
- Gráficos de dispersão coloridos por categoria
- Tabela de médias de Y por categoria

**Por quê:**
- Visualizar diferenças entre categorias antes da modelagem
- Identificar outliers específicos de certas categorias
- Validar se faz sentido incluir a categórica no modelo

### 3.8 Interações entre Categórica e Contínuas

**Quando considerar (será explorado na etapa 8):**
- Se o efeito de uma variável contínua **muda** conforme a categoria
- Exemplo: "efeito de temperatura sobre vendas é diferente por região"

**Como:**
- Criar termos de interação: `dummy_Sul * Temperatura`
- Será testado na seção de melhorias do modelo

**Por quê fazer depois:**
- Primeiro validar efeito principal da categórica
- Depois explorar se há efeitos diferenciados por categoria

### 3.9 Checklist de Variáveis Categóricas

Antes de prosseguir para correlações, verificar:
- [ ] Todas categóricas identificadas
- [ ] Dummies criadas (regra k-1 aplicada)
- [ ] Categoria de referência escolhida e documentada
- [ ] Nomes das dummies são claros
- [ ] Não existe dummy trap (todas dummies + intercept)
- [ ] Visualizações mostram diferenças entre categorias
- [ ] Dataset atualizado com dummies (remover coluna original categórica)

---

## 4. ANÁLISE DE CORRELAÇÃO LINEAR

> 📓 **Referência**: `simple_linear_regression.ipynb` - seção "Escolha das variáveis explicativas"

### 4.1 Matriz de Correlação de Pearson
**O que fazer:**
- Calcular correlação entre Y e cada X
- Calcular correlação entre todos os pares de variáveis (matriz completa)
- Criar heatmap da matriz de correlação

**Por quê:**
- Identificar quais Xs têm relacionamento forte com Y (candidatas ao modelo)
- Ver se existem correlações altas entre Xs (alerta de multicolinearidade)
- Fundamenta a inclusão/exclusão de variáveis no modelo

### 4.2 Testes de Significância das Correlações
**O que fazer:**
- Testar se cada correlação é significativamente diferente de zero (teste t)
- Analisar p-valores

**Por quê:**
- Uma correlação pode ser numericamente alta por acaso
- P-valor < 0.05 indica que há evidência de correlação real na população

### 4.3 Visualização e Interpretação
**O que fazer:**
- Ordenar variáveis por força de correlação com Y
- Destacar as mais promissoras

**Por quê:**
- Orientar quais variáveis têm mais potencial explicativo
- Priorizar variáveis para o modelo inicial

---

## 4. MODELO INICIAL (Regressão Múltipla Completa)

> 📓 **Referência**: `multiple_linear_regression.ipynb` - ajuste do modelo completo

### 4.1 Ajuste do Modelo com Todas as Variáveis
**O que fazer:**
- Ajustar modelo de regressão incluindo TODAS as variáveis explicativas disponíveis
- Y ~ X₁ + X₂ + ... + Xₖ

**Por quê:**
- Estabelecer um **ponto de partida** para comparações futuras
- Ver o desempenho máximo possível com todas as informações
- Identificar problemas que precisam ser resolvidos

### 4.2 Análise dos Coeficientes
**O que fazer:**
- Examinar os coeficientes β estimados
- Ver os erros-padrão e p-valores de cada coeficiente

**Por quê:**
- Coeficientes com p-valor alto (> 0.05) podem não ser significativos
- Sinais dos coeficientes devem fazer sentido prático
- Erros-padrão muito altos indicam instabilidade (possível multicolinearidade)

### 4.3 R² e R² Ajustado
**O que fazer:**
- Registrar R² e R² ajustado do modelo completo

**Por quê:**
- R² indica quanto da variabilidade de Y é explicada
- R² ajustado penaliza modelos com muitas variáveis
- Métrica fundamental para comparar modelos

### 4.4 Estatística F Global (ANOVA)
**O que fazer:**
- Analisar o teste F da tabela ANOVA
- Verificar se o p-valor é significativo

**Por quê:**
- Testa se o modelo como um todo é útil (H₀: todos os βs = 0)
- Se p-valor < 0.05, pelo menos uma variável é relevante
- **Valida que o modelo de regressão faz sentido**

---

## 6. ANÁLISE DE MULTICOLINEARIDADE

> 📓 **Referência**: `multicollinearity.ipynb` - cálculo e interpretação de VIF

### 6.1 Cálculo do VIF (Variance Inflation Factor)
**O que fazer:**
- Calcular VIF para cada variável explicativa
- Identificar variáveis com VIF > 10 (ou > 5 em critérios mais rigorosos)

**Por quê:**
- **Multicolinearidade ocorre quando as variáveis X estão muito correlacionadas entre si**
- Isso causa: coeficientes instáveis, erros-padrão inflados, dificuldade de interpretação
- **Precisa ser resolvido ANTES de continuar**
- VIF alto indica que uma variável é "explicada" pelas outras

### 6.2 Interpretação e Decisões
**O que fazer:**
- Identificar quais variáveis têm VIF problemático
- Analisar o contexto prático: faz sentido remover alguma?

**Por quê:**
- Nem sempre é óbvio qual variável remover
- Considerar: relevância teórica, facilidade de medição, VIF

### 6.3 Remoção de Variáveis (se necessário)
**O que fazer:**
- Remover variável com maior VIF
- Recalcular VIF das restantes
- Repetir até todos VIFs < 10

**Por quê:**
- VIF é recalculado após cada remoção porque as relações mudam
- Garante estabilidade dos coeficientes estimados

---

## 7. SELEÇÃO DE VARIÁVEIS

> 📓 **Referência**: `model_selection.ipynb` - métodos stepwise, forward, backward e comparação de modelos

### 7.1 Método de Seleção
**O que fazer:**
- Escolher método: Stepwise, Forward, Backward, ou Best Subset
- Aplicar o método escolhido

**Por quê fazer DEPOIS da multicolinearidade:**
- Se houver multicolinearidade, os métodos de seleção ficam instáveis
- Resolver multicolinearidade primeiro garante seleção mais confiável

**Qual método escolher:**
- **Backward**: remove variáveis menos significativas uma a uma (mais comum)
- **Forward**: adiciona variáveis mais significativas uma a uma
- **Stepwise**: combinação de forward e backward

### 7.2 Comparação de Modelos
**O que fazer:**
- Comparar modelos candidatos usando:
  - AIC (Akaike Information Criterion) - menor é melhor
  - BIC (Bayesian Information Criterion) - menor é melhor
  - R² ajustado - maior é melhor
  - Cp de Mallows - próximo do número de parâmetros

**Por quê:**
- R² sempre aumenta com mais variáveis (favorece modelos complexos)
- AIC/BIC penalizam complexidade (favorecem parcimônia)
- **Queremos o melhor equilíbrio entre ajuste e simplicidade**

### 7.3 Escolha do Modelo Reduzido
**O que fazer:**
- Selecionar modelo com melhor desempenho nos critérios
- Validar que todos os coeficientes são significativos (p < 0.05)

**Por quê:**
- Modelo mais simples é mais fácil de interpretar
- Modelo com menos variáveis tende a generalizar melhor
- Parcimônia: princípio da navalha de Occam

---

## 8. TESTE DE FALTA DE AJUSTE

> 📓 **Referência**: `lack_of_fit_test.ipynb` - teste F para falta de ajuste com decomposição de erro puro

### 8.1 Verificar Existência de Réplicas
**O que fazer:**
- Verificar se existem observações com os mesmos valores de Xs mas Ys diferentes
- Contar quantos grupos de réplicas existem

**Por quê:**
- **O teste de falta de ajuste SÓ pode ser feito com réplicas**
- Réplicas permitem separar: erro aleatório puro vs. erro por modelo inadequado

### 8.2 Decomposição do Erro
**O que fazer:**
- Decompor Soma de Quadrados dos Resíduos em:
  - **Erro Puro**: variabilidade dentro de réplicas (aleatória)
  - **Falta de Ajuste**: variabilidade não explicada pelo modelo

**Por quê:**
- Erro puro é inevitável (variabilidade natural)
- Falta de ajuste indica que o modelo não captura o padrão real

### 8.3 Teste F para Falta de Ajuste
**O que fazer:**
- Calcular estatística F: (QM_falta_ajuste / QM_erro_puro)
- Analisar p-valor

**Por quê:**
- H₀: modelo é adequado (falta de ajuste = erro puro)
- P-valor < 0.05 indica que o modelo é inadequado
- Se modelo for inadequado, considerar melhorias (termos adicionais, transformações)

---

## 9. TERMOS ADICIONAIS (Melhorias do Modelo)

> 📓 **Referências**:
> - Interações: `interaction_between_variables.ipynb`
> - Polinômios: `polynomial_regression.ipynb`
> - Transformações: `transformations.ipynb`

### 9.1 Investigação de Interações

> 📓 `interaction_between_variables.ipynb` - modelos aditivos vs. multiplicativos
**O que fazer:**
- Criar termos de interação: X₁×X₂, X₁×X₃, etc.
- Ajustar modelos com interações
- Testar significância dos termos de interação

**Quando considerar:**
- Quando o efeito de X₁ sobre Y **depende** do valor de X₂
- Exemplo: efeito de temperatura pode depender de umidade

**Por quê:**
- Modelos aditivos assumem efeitos independentes
- Interações capturam efeitos combinados
- Teste F compara modelo aditivo vs. multiplicativo
- Melhora ajuste quando efeitos não são independentes

### 9.2 Investigação de Termos Polinomiais

> 📓 `polynomial_regression.ipynb` - seleção de ordem polinomial e ponto ótimo

**O que fazer:**
- Criar termos quadráticos (X²), cúbicos (X³), etc.
- Ajustar modelos polinomiais de diferentes ordens
- Comparar usando AIC/BIC

**Quando considerar:**
- Quando scatter plot mostra curvatura (não é linear)
- Quando resíduos mostram padrão sistemático

**Por quê:**
- Relações reais nem sempre são lineares
- Polinômios capturam curvatura
- **Cuidado**: ordem muito alta causa overfitting

### 9.3 Transformações de Variáveis

> 📓 `transformations.ipynb` - Box-Cox e modelos intrinsecamente lineares

**O que fazer:**
- **Transformação de Y**: Box-Cox (encontra melhor potência)
- **Transformação de X**: log, raiz quadrada, inverso

**Quando considerar:**
- Distribuição de Y é assimétrica
- Relação Y vs X não é linear mas pode ser linearizada
- Variância dos resíduos não é constante

**Por quê fazer DEPOIS da seleção:**
- Transformações mudam as relações entre variáveis
- Melhor fazer em modelo já simplificado
- **Modelos intrinsecamente lineares** (exponencial, potência) viram lineares após transformação

---

## 10. MODELO FINAL

> 📓 **Referência**: `multiple_linear_regression.ipynb` - interpretação de coeficientes e R²

### 10.1 Definição do Modelo Final
**O que fazer:**
- Escolher o modelo após todas as etapas anteriores
- Escrever a equação completa do modelo

**Por quê:**
- Este é o modelo que será reportado no trabalho
- Deve incluir: variáveis selecionadas + transformações + interações/polinômios (se significativos)

### 10.2 Estimativas dos Coeficientes
**O que fazer:**
- Reportar todos os coeficientes β com seus valores
- Calcular intervalos de confiança 95% para cada β

**Por quê:**
- Intervalos mostram a incerteza das estimativas
- Se IC não inclui zero, coeficiente é significativo
- Comunica precisão das estimativas

### 10.3 Interpretação dos Parâmetros
**O que fazer:**
- Interpretar cada coeficiente no contexto do problema
- Explicar o significado prático (não apenas estatístico)

**Exemplo:**
- β₁ = 2.5 → "Cada unidade adicional de X₁ aumenta Y em 2.5 unidades, mantendo outras variáveis constantes"

**Por quê:**
- Interpretação é essencial para comunicar resultados
- Conecta estatística com realidade prática
- Dá significado aos números

### 10.4 R² e Variância do Erro
**O que fazer:**
- Reportar R² e R² ajustado do modelo final
- Calcular estimativa de σ² (variância do erro)

**Por quê:**
- R² indica poder explicativo do modelo
- σ² quantifica variabilidade não explicada
- Métricas essenciais para avaliar qualidade do ajuste

### 10.5 Testes de Significância
**O que fazer:**
- Confirmar que teste F global é significativo
- Confirmar que todos os coeficientes têm p < 0.05

**Por quê:**
- Validação final do modelo
- Garantir que nenhuma variável irrelevante permaneceu

---

## 11. DIAGNÓSTICO DE RESÍDUOS

> 📓 **Referência**: `residual_analytics.ipynb` - análise gráfica completa e testes formais

### 11.1 Por Que Fazer DEPOIS de Definir o Modelo Final?
**Motivo:**
- Resíduos dependem do modelo ajustado
- Não faz sentido diagnosticar modelos intermediários
- **Diagnóstico valida se o modelo final atende os pressupostos**

### 11.2 Análise Gráfica

#### Gráfico 1: Resíduos vs. Valores Ajustados
**O que procurar:**
- Padrão aleatório em torno de zero → ✅ OK
- Padrão em forma de cone → ❌ Heterocedasticidade
- Padrão de curvatura → ❌ Não-linearidade

**Por quê:**
- Valida linearidade e homocedasticidade

#### Gráfico 2: Q-Q Plot (Quantil-Quantil)
**O que procurar:**
- Pontos próximos à linha diagonal → ✅ Normalidade OK
- Desvios nas caudas → ❌ Distribuição não-normal

**Por quê:**
- Valida pressuposição de normalidade dos erros

#### Gráfico 3: Scale-Location
**O que procurar:**
- Linha horizontal com dispersão uniforme → ✅ Homocedasticidade
- Dispersão crescente → ❌ Heterocedasticidade

**Por quê:**
- Outra forma de validar variância constante

#### Gráfico 4: Resíduos vs. Leverage
**O que procurar:**
- Pontos dentro da área normal → ✅ OK
- Pontos fora (alta distância de Cook) → ❌ Influentes

**Por quê:**
- Identifica observações que influenciam muito o ajuste

### 11.3 Testes Formais

#### Teste de Shapiro-Wilk (Normalidade)
**O que fazer:**
- H₀: resíduos seguem distribuição normal
- Se p > 0.05 → não rejeita normalidade ✅

**Por quê:**
- Complementa análise visual do Q-Q plot
- Importante para validade dos intervalos de confiança

#### Teste de Breusch-Pagan (Homocedasticidade)
**O que fazer:**
- H₀: variância dos resíduos é constante
- Se p > 0.05 → não rejeita homocedasticidade ✅

**Por quê:**
- Heterocedasticidade invalida erros-padrão (inferência fica errada)

#### Teste de Durbin-Watson (Independência)
**O que fazer:**
- Estatística próxima de 2 indica independência
- Valores < 1.5 ou > 2.5 indicam autocorrelação

**Por quê:**
- Importante se dados têm ordem temporal/espacial
- Autocorrelação invalida testes de significância

### 11.4 Ações Corretivas (Se Pressupostos Falharem)
**O que fazer:**
- **Heterocedasticidade**: transformar Y (Box-Cox), usar MQP (Mínimos Quadrados Ponderados)
- **Não-normalidade**: transformar Y, aumentar amostra, usar métodos robustos
- **Não-linearidade**: adicionar termos polinomiais, transformar variáveis
- **Dependência**: modelar estrutura de correlação (séries temporais)

**Por quê:**
- Violações graves comprometem validade das conclusões
- Sempre testar se as correções propostas foram efetivas

---

## 12. OBSERVAÇÕES INFLUENTES

> 📓 **Referência**: Slides `T69_DeteccaoObservacoesInfluentes_alunos.pdf` (notebook a implementar)
>
> ⚠️ **Nota**: Este é o único tópico que ainda não tem notebook de referência implementado.

### 12.1 Por Que Analisar Influentes?
**Motivo:**
- Uma única observação atípica pode distorcer todo o modelo
- Importante distinguir:
  - **Outlier em Y**: valor de Y discrepante (resíduo alto)
  - **Outlier em X**: valor de X extremo (leverage alto)
  - **Influente**: observação que muda muito o modelo se removida

### 12.2 Medidas de Influência

#### Distância de Cook
**O que fazer:**
- Calcular para cada observação
- Valores > 1 (ou > 4/n) indicam observação influente

**Por quê:**
- Combina leverage e tamanho do resíduo
- Mede impacto da observação no ajuste completo

#### Leverage (Hat Values)
**O que fazer:**
- Calcular valores na diagonal da matriz hat
- Valores > 2p/n (ou 3p/n) indicam leverage alto

**Por quê:**
- Identifica observações extremas no espaço das variáveis X
- Alto leverage = potencial de influência

#### DFBETAS
**O que fazer:**
- Mede mudança em cada coeficiente ao remover observação
- Valores > 2/√n indicam influência

**Por quê:**
- Mostra quais coeficientes são mais afetados
- Mais específico que Cook

### 12.3 Reajuste do Modelo
**O que fazer:**
- Remover observações identificadas como influentes
- Reajustar o modelo final
- Comparar coeficientes, R², significâncias

**Por quê:**
- Avaliar robustez do modelo
- Decidir se influentes devem ser excluídos

### 12.4 Decisão sobre Exclusão
**Critérios:**
- **Excluir se**: erro de medição, registro incorreto, observação anômala comprovada
- **NÃO excluir se**: observação legítima, representa fenômeno real

**Por quê:**
- Remover observações válidas = viés
- Manter observações erradas = modelo distorcido
- Documentar todas as decisões tomadas

---

## 13. PREDIÇÃO

> 📓 **Referência**: `simple_linear_regression.ipynb` - seção final com IC e IP

### 13.1 Escolha de Valores para Predição
**O que fazer:**
- Selecionar valores realistas para as variáveis X
- **IMPORTANTE**: valores dentro do intervalo observado nos dados

**Por quê:**
- Predição fora da faixa de dados = extrapolação = arriscado
- Modelo pode não se comportar bem fora do domínio de treinamento

### 13.2 Intervalos de Confiança para a Média
**O que fazer:**
- Calcular estimativa pontual de E(Y|X)
- Calcular IC 95% para a resposta média

**Interpretação:**
- "Com 95% de confiança, a resposta média quando X = x₀ está entre [a, b]"

**Por quê:**
- Quantifica incerteza sobre o valor esperado
- Útil para tomada de decisão

### 13.3 Intervalos de Predição para Valores Individuais
**O que fazer:**
- Calcular IP 95% para uma nova observação individual

**Diferença do IC:**
- **IC**: incerteza sobre a média (mais estreito)
- **IP**: incerteza sobre valor individual (mais largo, inclui σ²)

**Interpretação:**
- "Com 95% de confiança, uma nova observação com X = x₀ terá Y entre [c, d]"

### 13.4 Visualização (Se Modelo Univariado)
**O que fazer:**
- Plotar dados originais
- Plotar linha de regressão
- Plotar banda de confiança (IC)
- Plotar banda de predição (IP)

**Por quê:**
- Visualização facilita comunicação
- Mostra graficamente a diferença entre IC e IP

---

## 14. RESUMO E SÍNTESE FINAL

### 14.1 Modelo Final Completo
**O que incluir:**
- Equação do modelo com coeficientes estimados
- R² e R² ajustado
- σ² (variância do erro)
- Todas as variáveis incluídas e suas interpretações

### 14.2 Principais Conclusões
**O que reportar:**
- Quais variáveis são mais importantes?
- Qual o poder explicativo do modelo?
- O modelo atende os pressupostos?
- Existem limitações identificadas?

### 14.3 Limitações
**Exemplos:**
- Tamanho de amostra pequeno
- Variáveis importantes podem estar ausentes
- Pressupostos parcialmente violados
- Dados observacionais (não experimentais) = não estabelece causalidade

### 14.4 Recomendações Futuras
**Exemplos:**
- Coletar mais dados
- Incluir outras variáveis explicativas
- Testar modelos não-lineares alternativos
- Validar em novos dados

---

## 🎯 CHECKLIST DE ANÁLISE COMPLETA

### Etapas Essenciais
- [ ] **Preparação**: Dados carregados, limpos e formatados corretamente
- [ ] **Exploração**: Estatísticas descritivas e visualizações iniciais realizadas
- [ ] **Categóricas**: Variáveis categóricas transformadas em dummies (se aplicável)
- [ ] **Correlações**: Matriz de correlação calculada e analisada
- [ ] **Modelo Inicial**: Modelo com todas variáveis ajustado e avaliado
- [ ] **Multicolinearidade**: VIF calculado e problemas resolvidos
- [ ] **Seleção**: Método de seleção aplicado e modelo reduzido escolhido
- [ ] **Falta de Ajuste**: Teste realizado (se houver réplicas)
- [ ] **Melhorias**: Interações, polinômios ou transformações investigadas
- [ ] **Modelo Final**: Modelo definitivo escolhido e documentado
- [ ] **Diagnóstico**: Pressupostos verificados (gráficos + testes)
- [ ] **Influentes**: Observações problemáticas identificadas e tratadas
- [ ] **Predição**: Intervalos de confiança e predição calculados

### Documentação e Comunicação
- [ ] Equação do modelo final clara e completa
- [ ] Coeficientes interpretados no contexto do problema
- [ ] R² e σ² reportados
- [ ] Pressupostos validados ou violações documentadas
- [ ] Limitações do modelo identificadas
- [ ] Visualizações informativas e bem formatadas

---

## 📚 REFERÊNCIA RÁPIDA AOS NOTEBOOKS

| Etapa da Análise | Notebook de Referência | Status |
|------------------|------------------------|--------|
| **1. Preparação** | `simple_linear_regression.ipynb` | ✅ |
| **2. Exploração** | `simple_linear_regression.ipynb` | ✅ |
| **3. Variáveis Categóricas** | `categorical_linear_regression.ipynb` | ✅ |
| **4. Correlação Linear** | `simple_linear_regression.ipynb` | ✅ |
| **5. Modelo Inicial** | `multiple_linear_regression.ipynb` | ✅ |
| **6. Multicolinearidade** | `multicollinearity.ipynb` | ✅ |
| **7. Seleção de Variáveis** | `model_selection.ipynb` | ✅ |
| **8. Falta de Ajuste** | `lack_of_fit_test.ipynb` | ✅ |
| **9.1 Interações** | `interaction_between_variables.ipynb` | ✅ |
| **9.2 Polinômios** | `polynomial_regression.ipynb` | ✅ |
| **9.3 Transformações** | `transformations.ipynb` | ✅ |
| **10. Modelo Final** | `multiple_linear_regression.ipynb` | ✅ |
| **11. Diagnóstico** | `residual_analytics.ipynb` | ✅ |
| **12. Influentes** | Slides `T69` | ⚠️ A implementar |
| **13. Predição** | `simple_linear_regression.ipynb` | ✅ |

### Notebooks do Curso (em ordem de complexidade)

1. `simple_linear_regression.ipynb` - Regressão linear simples (fundamentos)
2. `multiple_linear_regression.ipynb` - Regressão linear múltipla
3. `categorical_linear_regression.ipynb` - Variáveis categóricas (dummies)
4. `residual_analytics.ipynb` - Análise de resíduos
5. `interaction_between_variables.ipynb` - Interações (T62)
6. `multicollinearity.ipynb` - Multicolinearidade (T63)
7. `model_selection.ipynb` - Seleção de modelos (T64)
8. `transformations.ipynb` - Transformações Box-Cox (T65)
9. `polynomial_regression.ipynb` - Regressão polinomial (T66)
10. `lack_of_fit_test.ipynb` - Teste de falta de ajuste (T67)

### Slides Adicionais

- `T68_MQPonderados_alunos.pdf` - Mínimos Quadrados Ponderados
- `T69_DeteccaoObservacoesInfluentes_alunos.pdf` - **Observações Influentes** ⚠️

---

## 💡 DICAS FINAIS

### Ordem Lógica é Fundamental
- Cada etapa prepara a próxima
- Não pular etapas (exemplo: não fazer diagnóstico antes de selecionar variáveis)
- Documentar decisões tomadas em cada passo

### Interpretação > Matemática
- Análises devem ter interpretações práticas
- Conectar resultados estatísticos com o contexto real
- Foco: o que foi feito, por quê, e o que significa

### Parcimônia
- Nem todo gráfico gerado precisa ser incluído
- Selecionar os mais informativos
- Qualidade > quantidade

### Honestidade Científica
- Se pressupostos foram violados, documentar
- Se modelo tem limitações, discutir abertamente
- Sugerir melhorias mesmo que não implementadas

---

## 📖 APÊNDICE: Uso para Trabalhos Acadêmicos

Se você está usando este guia para um trabalho acadêmico, considere:

### Estrutura de Relatório Sugerida
1. **Capa** - Título, autores, instituição
2. **Resumo** - Contexto, objetivos, métodos, resultados principais
3. **Introdução** - Motivação, revisão de literatura, objetivos
4. **Materiais e Métodos** - Dados, ferramentas, processo de análise
5. **Resultados** - Análises realizadas e achados principais
6. **Discussão** - Interpretação dos resultados, comparação com literatura
7. **Conclusão** - Síntese, limitações, trabalhos futuros
8. **Referências** - Fontes citadas

### Dicas para Relatório Acadêmico
- Não incluir código no corpo do texto (usar apêndice se necessário)
- Outputs devem ser formatados como tabelas/figuras profissionais
- Todas figuras e tabelas devem ser numeradas e referenciadas no texto
- Focar em interpretação, não em detalhes técnicos da implementação
- Ser transparente sobre limitações e pressupostos não atendidos

---

**Última Atualização**: Outubro 2025
