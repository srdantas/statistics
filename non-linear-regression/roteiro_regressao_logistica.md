# GUIA PRÁTICO: Análise de Regressão Logística Binária
> **Objetivo**: Guia passo a passo para construir uma análise completa de regressão logística binária, do carregamento dos dados até a interpretação do modelo final. Ele não pressupõe nada sobre os dados: vale para qualquer resposta com duas classes.
>
> Faz parte da disciplina de Regressão Não Linear (ver [README](README.md)). Teoria com exemplos: [`01_maxima_verossimilhanca.ipynb`](01_maxima_verossimilhanca.ipynb) e [`02_regressao_logistica.ipynb`](02_regressao_logistica.ipynb).

---

## ANTES DE COMEÇAR: AS 5 IDEIAS QUE SUSTENTAM TUDO

Releia esta parte sempre que algum passo do fluxo parecer "mágico".

### 1. O que queremos modelar
A resposta só assume dois valores: $Y \in \{0, 1\}$ (1 = "evento", 0 = "não evento").
Não queremos prever o valor de $Y$ diretamente, e sim a **probabilidade** de ele ser 1, dadas as explicativas:

$$
p(x) = P(Y = 1 \mid x)
$$

### 2. Por que a regressão linear não serve
Se ajustarmos $Y = \beta_0 + \beta_1 x + \varepsilon$ por mínimos quadrados (o chamado *modelo de probabilidade linear*):
- as predições podem sair **fora de [0, 1]**, o que não faz sentido para uma probabilidade;
- a variância de $Y$ é $p(1-p)$, que muda com $x$. A **heterocedasticidade** vem da própria construção do modelo;
- os erros só assumem dois valores, então **não são normais**.

Ou seja, as suposições da regressão linear que estudamos falham por definição.

### 3. Chance (odds) e logit: o truque que lineariza o problema
A probabilidade fica presa em $[0, 1]$. Aplicamos então duas transformações:

| Escala | Fórmula | Intervalo |
|---|---|---|
| Probabilidade | $p$ | $[0, 1]$ |
| Chance (odds) | $\dfrac{p}{1-p}$ | $[0, \infty)$ |
| Log-chance (logit) | $\ln\left(\dfrac{p}{1-p}\right)$ | $(-\infty, \infty)$ |

Exemplo: $p = 0{,}8$ → chance $= 0{,}8/0{,}2 = 4$ ("4 para 1") → logit $= \ln 4 \approx 1{,}39$.

Na escala logit, a reta não tem mais restrição de intervalo, então **é nela que colocamos o modelo linear**:

$$
\ln\left(\frac{p(x)}{1 - p(x)}\right) = \beta_0 + \beta_1 x_1 + \dots + \beta_k x_k = \eta
$$

Para voltar à probabilidade, usamos a inversa, a função **logística (sigmoide)**:

$$
p(x) = \frac{1}{1 + e^{-\eta}}
$$

### 4. Estimação: máxima verossimilhança no lugar de mínimos quadrados
Cada observação é uma Bernoulli. A **verossimilhança** mede o quão prováveis são os dados observados para um dado vetor $\beta$:

$$
L(\beta) = \prod_{i=1}^{n} p_i^{\,y_i} (1 - p_i)^{\,1 - y_i}
\qquad
\ell(\beta) = \sum_{i=1}^{n} \left[ y_i \ln p_i + (1 - y_i)\ln(1 - p_i) \right]
$$

- Escolhemos o $\hat\beta$ que **maximiza** $\ell(\beta)$.
- Não existe fórmula fechada como $(X^TX)^{-1}X^TY$. A solução é **iterativa** (Newton-Raphson / IRLS), e por isso o software fala em "convergência".
- O papel da SQRes passa a ser da **deviance**: $D = -2\,\ell(\hat\beta)$. Quanto menor, melhor o ajuste.

> Ligação com o que você já viu: na regressão linear com erros normais, MQ **é** máxima verossimilhança (`slides_02`). O AIC e o BIC de `model_selection.ipynb` já usam $\ell(\hat\theta)$. A receita geral da máxima verossimilhança está em `01_maxima_verossimilhanca.ipynb`.

### 5. Interpretação: razão de chances (odds ratio)
O coeficiente $\beta_j$ é a variação no **logit** quando $x_j$ aumenta 1 unidade (com as demais fixas). Como logit não é intuitivo, usamos a exponencial:

$$
OR_j = e^{\beta_j}
$$

**Aumentar $x_j$ em 1 unidade multiplica a chance do evento por $e^{\beta_j}$.**
- $OR > 1$: aumenta a chance ($\beta > 0$)
- $OR = 1$: não altera ($\beta = 0$)
- $OR < 1$: diminui a chance ($\beta < 0$)

Exemplo: $\beta_j = 0{,}4$ → $e^{0,4} \approx 1{,}49$ → cada unidade a mais de $x_j$ aumenta a chance em ~49%.
⚠️ Isso vale para a **chance**, não para a probabilidade. O efeito na probabilidade depende do ponto da curva em que se está.

---

## TABELA DE EQUIVALÊNCIAS: LINEAR → LOGÍSTICA

| Na regressão linear | Na regressão logística |
|---|---|
| Resposta contínua | Resposta binária (0/1) |
| Modela $E[Y \mid x]$ diretamente | Modela o logit de $p(x)$ |
| Mínimos quadrados | Máxima verossimilhança |
| SQRes | Deviance ($-2\ell$) |
| Teste t para cada $\beta$ | Teste de **Wald** (estatística z) |
| Teste F / F parcial (modelos aninhados) | Teste da **Razão de Verossimilhança** (χ²) |
| $R^2$ | **Pseudo-$R^2$** (McFadden) |
| $\beta$ = variação em $Y$ | $e^\beta$ = razão de chances |
| Resíduos ordinários / padronizados | Resíduos de **Pearson** e de **deviance** |
| Teste de falta de ajuste | Teste de **Hosmer-Lemeshow** + calibração |
| Predição = valor de $\hat Y$ | Predição = probabilidade → classe via **ponto de corte** |
| Normalidade e homocedasticidade | **Não se aplicam** |
| Multicolinearidade (VIF) | Igual |
| Variáveis dummy, interações | Igual |
| AIC, BIC, stepwise | Igual |

---

## VISÃO GERAL DO FLUXO

1.  Preparação
2.  Entendimento da variável resposta
3.  Análise descritiva das explicativas (em relação à resposta)
4.  Limpeza e preparação dos dados
5.  Separação treino / teste
6.  Análise univariada (cada explicativa contra a resposta)
7.  Análise de multicolinearidade
8.  Modelo inicial e leitura do resultado
9.  Modelos com categóricas e interações (comparação via razão de verossimilhança)
10. Seleção de modelo
11. Diagnóstico (suposições, resíduos, observações influentes)
12. Qualidade do ajuste (goodness of fit)
13. Desempenho preditivo (no conjunto de teste)
14. Interpretação e modelo final

> Assim como na linear, o fluxo **não é uma linha reta**: os passos 11, 12 e 13 podem mandar você de volta ao 8, 9 ou 10.

---

## 1. Preparação

**Objetivo:** ambiente e dados carregados.

- Imports: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy.stats`, `statsmodels.api` / `statsmodels.formula.api`, `sklearn.model_selection` e `sklearn.metrics`.
- Carregar a base e conferir `shape`, `dtypes`, `head()` e `info()`.

> **statsmodels** dá a parte **inferencial** (p-valores, IC, deviance, testes), que é o foco de um TCC em estatística.
> **scikit-learn** é útil para separar treino/teste e calcular métricas. O `LogisticRegression` dele aplica **regularização por padrão**, então os coeficientes não batem com a máxima verossimilhança "pura".

---

## 2. Entendimento da variável resposta

**Objetivo:** saber exatamente o que é o "1" e quão raro ele é.

- **Definir o evento:** qual categoria é o 1? Toda a interpretação (odds ratios, sensibilidade) depende disso.
- **Proporção de classes:** contagem e % de 0 e 1.
  - Classes muito desbalanceadas (ex.: 5% de 1) **não impedem** a logística, mas afetam o ponto de corte (passo 13) e as métricas escolhidas.
- **Eventos por variável (EPV):** pegue o número de observações da **classe menos frequente** e divida pelo número de parâmetros que pretende estimar. A regra prática é **EPV ≥ 10**. Abaixo disso, as estimativas ficam instáveis.

---

## 3. Análise descritiva das explicativas

**Objetivo:** ver como cada explicativa se comporta **separada por classe** da resposta.

**Quantitativas:**
- `describe()` geral e por classe (`groupby(resposta)`).
- Boxplots / histogramas sobrepostos por classe. Se as distribuições se deslocam entre as classes, a variável tende a discriminar.

**Categóricas:**
- Tabela de contingência (`pd.crosstab`) entre a variável e a resposta.
- Proporção de 1 em cada categoria.
- ⚠️ Categoria com **0% ou 100%** de eventos causa **separação** (o coeficiente vai para ±∞ e o modelo não converge). Anote para tratar no passo 4.

> Diferença da linear: aqui o gráfico de dispersão de $x$ contra $Y$ ajuda pouco, porque os pontos ficam empilhados em duas linhas (0 e 1).

---

## 4. Limpeza e preparação dos dados

**Objetivo:** base pronta para modelar.

- Valores ausentes e inválidos (remover ou imputar, e **justificar** a escolha).
- **Vazamento de informação (data leakage):** remover colunas que "contêm a resposta" ou que só são conhecidas depois dela.
- Remover identificadores (IDs).
- Categóricas:
  - agrupar categorias raras ou com separação;
  - escolher a **categoria de referência** (a dummy omitida). Os odds ratios das outras categorias serão **comparados a ela**.
- Escalas: não são obrigatórias, mas a interpretação muda. Ex.: "por hora" vs. "por minuto". Às vezes vale reescalar para a unidade fazer sentido.

---

## 5. Separação treino / teste

**Objetivo:** reservar dados que o modelo **nunca viu** para avaliar a predição honestamente (`slides_10`, `slides_03`).

- Separar **antes** de selecionar o modelo (ex.: 70/30 ou 80/20).
- **Estratificar** pela resposta (`stratify=y`), para manter a proporção de classes nos dois conjuntos.
- Os passos 6 a 12 usam **só o treino**. O teste só é usado no passo 13.

> Se o foco do trabalho for apenas **inferência** (explicar a relação), há quem modele com a base toda. Se houver qualquer objetivo de **predição**, separe.

---

## 6. Análise univariada

**Objetivo:** triagem inicial de cada explicativa, ainda sozinha (substitui a "análise de correlações" da linear).

- **Categóricas:** teste **qui-quadrado** de independência com a resposta.
- **Quantitativas:** comparação entre as classes (teste t ou Mann-Whitney).
- **Logística simples** com cada variável isolada: anotar $\beta$, OR e p-valor.
  - Critério clássico (Hosmer & Lemeshow): levar ao modelo múltiplo as variáveis com **p < 0,20–0,25**. O critério é mais frouxo que 0,05 de propósito, para não descartar cedo uma variável que ganha força em conjunto.
- **Logit empírico** (para quantitativas): dividir $x$ em faixas (ex.: decis), calcular a proporção de 1 em cada faixa, transformar em logit e plotar contra $x$.
  - Se o gráfico se aproxima de uma **reta**, $x$ entra linear.
  - Se for curvo, considere $x^2$, log ou faixas (isso é retomado no passo 11).

---

## 7. Análise de multicolinearidade

**Objetivo:** igual à linear: explicativas muito correlacionadas entre si inflam os erros-padrão.

- Matriz de correlação entre as explicativas.
- **VIF** (o mesmo cálculo de `multicollinearity.ipynb`, que depende só das explicativas, não da resposta).
- Sintoma no modelo: coeficientes com sinal "trocado" ou erro-padrão enorme.

---

## 8. Modelo inicial e leitura do resultado

**Objetivo:** ajustar o primeiro modelo múltiplo e **aprender a ler a saída**. Este é o passo mais importante para a prova e para o TCC.

```python
modelo = smf.logit('resposta ~ x1 + x2 + C(x3)', data=treino).fit()
modelo.summary()
```

**O que ler, item por item:**

| Item | O que é | Como interpretar |
|---|---|---|
| `converged` | O algoritmo iterativo terminou? | Precisa ser `True`. Se não for, suspeite de separação. |
| `coef` | $\hat\beta_j$ na escala logit | Sinal = direção do efeito |
| `std err` | Erro-padrão de $\hat\beta_j$ | Muito grande → multicolinearidade ou separação |
| `z`, `P>\|z\|` | Teste de **Wald**: $z = \hat\beta_j / EP$ | $H_0: \beta_j = 0$ |
| `[0.025 0.975]` | IC 95% para $\beta_j$ | Se contém 0, não é significativo |
| `Log-Likelihood` | $\ell(\hat\beta)$ do modelo | Usado na deviance, no AIC e no LRT |
| `LL-Null` | $\ell$ do modelo só com intercepto | Referência ("não sei nada") |
| `LLR p-value` | Teste da razão de verossimilhança: modelo vs. nulo | Equivalente ao **teste F global** da linear |
| `Pseudo R-squ.` | McFadden: $1 - \ell_{modelo}/\ell_{nulo}$ | **Não** é % de variância explicada; valores de 0,2–0,4 já são considerados bons |

**Odds ratios com IC:**
```python
np.exp(modelo.params)       # OR
np.exp(modelo.conf_int())   # IC 95% do OR → se contém 1, não é significativo
```

---

## 9. Modelos com categóricas e interações

**Objetivo:** construir modelos candidatos e compará-los de forma justa.

- **Aditivos:** incluir as categóricas relevantes do passo 6 (dummies via `C()`, como em `categorical_linear_regression.ipynb`).
- **Interações (opcional):** se houver motivo teórico ou sinal na descritiva (`interaction_between_variables.ipynb`).
  - ⚠️ Com interação, $e^{\beta}$ do termo principal só vale quando a outra variável é 0.
- **Comparar modelos aninhados: Teste da Razão de Verossimilhança (LRT)**, que substitui o F parcial:

$$
G = 2\left[\ell_{completo} - \ell_{reduzido}\right] = D_{reduzido} - D_{completo} \;\sim\; \chi^2_{gl}
$$

  onde gl = diferença no número de parâmetros. Um p-valor pequeno indica que as variáveis extras **melhoram** o modelo.
  - Para testar uma categórica com várias dummies **de uma vez**, use o LRT, e não o Wald de cada dummy.

---

## 10. Seleção de modelo

**Objetivo:** escolher entre os candidatos, equilibrando ajuste e parcimônia.

- **AIC / BIC**: mesma definição de `model_selection.ipynb` ($-2\ell + $ penalização). Menor é melhor.
- **Backward / forward / stepwise** usando AIC ou LRT, com as mesmas ressalvas da linear (p-valores inflados, ótimo local).
- **Opcional:** regularização (lasso/ridge, `slides_05` e `slides_06`), mais voltada à predição.
- O modelo final também precisa **fazer sentido** para o problema, e não só ter o menor AIC.

---

## 11. Diagnóstico

**Objetivo:** verificar as suposições que **de fato** existem na logística (são menos que na linear, mas existem).

**Suposições:**
1. **Linearidade no logit** para cada quantitativa (logit empírico do passo 6, teste de Box-Tidwell, ou inclusão de $x^2$ / splines).
2. **Independência** das observações (vem do desenho do estudo, ex.: sem medidas repetidas da mesma pessoa).
3. **Ausência de multicolinearidade forte** (passo 7).
4. **Ausência de separação** (convergência e erros-padrão razoáveis).

**Resíduos e influência** (`modelo.get_influence()` ou `sm.GLM(..., family=Binomial())`):
- Resíduos de **Pearson** e de **deviance**: procure valores com |r| > 2–3.
- **Alavancagem** (hat values) e **distância de Cook**: observações que mudam muito os $\hat\beta$.
- Mesma lógica de `slides/T69_DeteccaoObservacoesInfluentes`: investigar antes de remover.

> ⚠️ O gráfico de resíduos contra valores ajustados sempre mostra **duas "faixas"**, o que é normal na logística. **Não** procure normalidade nem variância constante.

---

## 12. Qualidade do ajuste (goodness of fit)

**Objetivo:** as probabilidades previstas condizem com as frequências observadas? (Substitui o teste de falta de ajuste.)

- **Teste de Hosmer-Lemeshow:** ordenar as observações por $\hat p$, dividir em ~10 grupos e comparar o número de eventos observados com o esperado em cada grupo (χ²).
  - $H_0$: o modelo se ajusta bem → aqui **queremos p-valor alto**.
  - Não existe no statsmodels; é implementado à mão (bom exercício).
- **Curva de calibração:** $\hat p$ médio vs. proporção observada por grupo. Quanto mais perto da diagonal, melhor.
- Pseudo-$R^2$ (passo 8) como medida complementar.

---

## 13. Desempenho preditivo (no conjunto de teste)

**Objetivo:** avaliar o modelo como **classificador** em dados novos. É a parte coberta por `slides_10_analise_discriminate.pdf`.

1. Obter $\hat p$ para o teste.
2. Escolher um **ponto de corte** $K$: classe prevista = 1 se $\hat p \geq K$.
   - $K = 0{,}5$ **não é obrigatório**. Com classes desbalanceadas costuma ser ruim (`slides_10`).
   - Opções: índice de Youden (máx. sensibilidade + especificidade − 1), custo dos erros ou proporção de eventos.
3. **Matriz de confusão** (VP, FP, VN, FN) e:
   - **Sensibilidade** = VP / (VP + FN): dos que são 1, quantos acertei
   - **Especificidade** = VN / (VN + FP): dos que são 0, quantos acertei
   - **Acurácia**: cuidado, ela é enganosa quando há desbalanceamento
4. **Curva ROC e AUC**: desempenho em **todos** os cortes possíveis.
   - AUC = 0,5 equivale ao acaso; 0,7–0,8 é aceitável; 0,8–0,9 é bom; > 0,9 é excelente.
5. **Brier score** (opcional): erro quadrático médio das probabilidades.

> Calcular essas métricas no **treino** dá uma visão otimista demais (overfitting, `slides_04`).

---

## 14. Interpretação e modelo final

**Objetivo:** comunicar o resultado, que é o que vai para o texto do TCC.

- Equação final na escala logit.
- **Tabela de odds ratios** com IC 95% e p-valor, interpretando cada uma em linguagem natural:
  - quantitativa: *"cada unidade a mais de X multiplica a chance de [evento] por OR, mantidas as demais constantes"*;
  - categórica: *"pertencer à categoria A, comparado à referência, multiplica a chance por OR"*.
- **Probabilidades preditas para perfis típicos** (ex.: "um indivíduo com tais características tem probabilidade estimada de 0,73"), que costumam ser mais intuitivas que o OR.
- Resumo do desempenho (AUC, sensibilidade e especificidade no corte escolhido) e da qualidade do ajuste.
- **Limitações:** associação ≠ causalidade, representatividade da amostra e variáveis não observadas.

---

## ONDE ESTUDAR NESTE REPO

| Tema | Material |
|---|---|
| Teoria da disciplina (Prof. Quinino) | `slides/Aula_Esp (1).pptx`, `slides/RL_Binomial.docx` |
| Logística feita no Excel (verossimilhança, razão de verossimilhança, HL, AIC) | `slides/Aula2.xls` e `slides/Aula3.xls`, aba `RL` |
| Máxima verossimilhança do zero | `01_maxima_verossimilhanca.ipynb` |
| Probabilidade, chance, logit | `02_regressao_logistica.ipynb` |
| MQ = MV sob normalidade | `machine-learning/slides/slides_02_elementos_previsao.pdf` |
| Classificação, corte, sensibilidade/especificidade, ROC | `machine-learning/slides/slides_10_analise_discriminate.pdf` |
| Treino/teste, overfitting | `slides_03`, `slides_04` |
| Seleção de variáveis, regularização | `slides_05`, `slides_06` |
| AIC/BIC via log-verossimilhança, stepwise | `linear-regression/model_selection.ipynb` |
| Dummies | `linear-regression/categorical_linear_regression.ipynb` |
| Interações | `linear-regression/interaction_between_variables.ipynb` |
| VIF | `linear-regression/multicollinearity.ipynb` |
| Observações influentes | `linear-regression/slides/T69_DeteccaoObservacoesInfluentes_alunos.pdf` |

**Referência clássica externa:** Hosmer, D. W.; Lemeshow, S.; Sturdivant, R. X. *Applied Logistic Regression* (3ª ed., Wiley, 2013). Boa parte deste roteiro (triagem univariada, linearidade no logit, teste HL) segue esse livro.
