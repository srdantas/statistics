# Regressão Não Linear

> Material de estudo da disciplina **Regressão Não Linear** (Prof. Roberto Quinino), da pós-graduação em Estatística Aplicada.
> A ideia central da disciplina: **se conhecemos a distribuição da resposta, podemos montar a verossimilhança e estimar o modelo maximizando-a.**

---

## Nota sobre o nome

Na disciplina, "regressão não linear" é tudo o que vai além da regressão linear com erro normal estimada por MQO. Na literatura, porém, os termos são outros:

- **Modelos Lineares Generalizados (MLG / GLM):** logística, Poisson, binomial negativa, exponencial e gama. São **lineares nos parâmetros** na escala da função de ligação (ex.: o logit é uma reta em β) e **não lineares** na escala da resposta.
- **Regressão não linear (sentido estrito):** modelos não lineares nos próprios parâmetros, como $y = \beta_0 e^{\beta_1 x} + \varepsilon$, em geral estimados por mínimos quadrados não lineares.
- A **Poisson generalizada** nem é um MLG clássico, mas também se estima por máxima verossimilhança. É o "qualquer distribuição, desde que a gente conheça" da disciplina.

Num texto formal (TCC, artigo), use os termos da literatura.

---

## A receita comum a todos os modelos

1. **Escolher a distribuição** pela natureza de Y: binária → Bernoulli, contagem → Poisson etc.
2. **Ligar a média às explicativas** por uma função de ligação. Por exemplo, $\ln\left(\frac{p}{1-p}\right) = X\beta$ na logística e $\ln \lambda = X\beta$ na Poisson.
3. **Escrever a verossimilhança** $L(\beta) = \prod f(y_i \mid \beta)$ e o seu log, $\ell(\beta) = \sum \ln f(y_i \mid \beta)$.
4. **Maximizar** $\ell(\beta)$. No Excel isso se fazia com o Solver; em Python, com `scipy.optimize` ou `statsmodels`; em R, com `glm`.
5. **Avaliar o modelo:**
   - **teste da razão de verossimilhança** para os coeficientes (modelo completo vs. restrito);
   - **deviance** contra o modelo saturado, para a qualidade do ajuste;
   - **AIC** para comparar modelos;
   - na logística, também o **Hosmer-Lemeshow** e a **classificação** com ponto de corte.

### Notação usada nas planilhas do professor
| Planilha | Significado |
|---|---|
| `Li`, `LnLi` | Verossimilhança e log-verossimilhança de cada observação |
| `LnL`, `Soma Ln`, `Sln` | Log-verossimilhança total, $\ell(\hat\beta)$ |
| `FVLSR` | Log-verossimilhança **sem restrição** (modelo completo) |
| `FVLCR` / `FVLR` | Log-verossimilhança **com restrição** (modelo sob $H_0$, ex.: $\beta_2 = 0$) |
| `Xobs` / `X` | Estatística da razão de verossimilhança: $2\,(\text{FVLSR} - \text{FVLCR}) \sim \chi^2$ |
| `Saturado`, `LnSaturado` | Modelo saturado (um parâmetro por observação), usado na deviance |

---

## Os modelos da disciplina

| Tipo de resposta | Modelo | Média e variância | Base de exemplo (`databases/`) |
|---|---|---|---|
| Binária (0/1) | **Logística** | $p = \frac{1}{1+e^{-X\beta}}$, $Var = p(1-p)$ | `assinatura_renovacao.csv` |
| Contagem | **Poisson** | $\lambda = e^{X\beta}$, $Var = \lambda$ | `defeitos_descoloracao.csv`, `atrasos.csv` |
| Contagem com superdispersão | **Binomial negativa** | $\mu = e^{X\beta}$, $Var = \mu + \mu^2/r$ | `atrasos.csv` |
| Contagem com super ou subdispersão | **Poisson generalizada** | parâmetro de dispersão $\alpha$ | `atrasos.csv` |
| Contínua positiva | **Exponencial** | $\mu = e^{X\beta}$, $Var = \mu^2$ | (ver observação abaixo) |
| Contínua positiva | **Gama** | $\mu = e^{X\beta}$, $Var = \mu^2/\nu$ | — |

**Sobre as bases** (extraídas de `slides/Aula3.xls`):
- **`assinatura_renovacao.csv`** (60 linhas): `renovou` (0/1) ~ `sexo` + `paginas_semana`.
- **`defeitos_descoloracao.csv`** (36 linhas): número de `defeitos` por hora em peças de resina ~ `horas_limpeza` + `temperatura` + `tamanho_parafuso`.
- **`atrasos.csv`** (12 linhas): número de `atrasos` ~ `distancia` + `qtd_sinais` + `periodo`.

Com essas bases, o `statsmodels` reproduz os resultados das planilhas até a 5ª casa decimal. Por exemplo, na logística: $\hat\beta = (-3{,}642;\ 3{,}400;\ 0{,}081)$, $\ell = -21{,}155$ e AIC $= 48{,}31$.

---

## Conteúdo desta pasta

### Notebooks (estudo, um de cada vez)
| Notebook | Conteúdo | Status |
|---|---|---|
| `01_maxima_verossimilhanca.ipynb` | Exemplo do filme A/B (grade do Excel → derivada → otimizador), log, curvatura e erro-padrão, exponencial, Normal = MQO | pronto |
| `02_regressao_logistica.ipynb` | Probabilidade, chance, logit (Parte 1); EMV, razão de chances, testes, HL, classificação | Parte 1 pronta |
| `03_poisson_binomial_negativa.ipynb` | Contagens e superdispersão | a fazer |
| `04_exponencial_gama.ipynb` | Resposta contínua positiva | a fazer |

### Roteiros práticos
- [`roteiro_regressao_logistica.md`](roteiro_regressao_logistica.md): passo a passo para analisar uma base real com regressão logística.

### Material do professor (`slides/`)
| Arquivo | Conteúdo |
|---|---|
| `Aula_Esp (1).pptx` | Slides: visão geral e regressão logística (modelo, exemplo da revista, EMV, razão de chances, razão de verossimilhança, HL, classificação) |
| `RL_Binomial.docx` | EMV do exemplo do filme A/B e comandos em R (`glm`, `car::Anova`) |
| `Modelos_Regressão.docx` | Fórmulas: EMV, Poisson, binomial negativa, Poisson generalizada, exponencial, gama |
| `EMV.xlsx` | EMV do filme A/B "na força bruta": $L(p)$ calculado para p de 0 a 1 |
| `Aula2.xls` | Logística (aba `RL`) e Poisson dos defeitos, resolvidas no Excel |
| `Aula3.xls` | Tudo da Aula 2 mais Poisson, binomial negativa e Poisson generalizada para os atrasos, e regressão exponencial |

### Livros indicados pelo professor
- Hosmer, Lemeshow & Sturdivant. *Applied Logistic Regression*, 3ª ed. (Wiley).
- Fox. *Applied Regression Analysis and Generalized Linear Models*, 3ª ed. (SAGE).
- Agresti. *An Introduction to Categorical Data Analysis*, 3ª ed. (Wiley).

---

## Pontos a conferir
- **Poisson generalizada (`Modelos_Regressão.docx`):** a fórmula da distribuição, a média ($\mu$) e a variância ($\mu/(1-\alpha)^3$) parecem vir de parametrizações diferentes. Pela fórmula escrita, a média seria $\mu/(1-\alpha)$.
- **Regressão exponencial (`Aula3.xls`, aba `Regre_Expoencial`):** o enunciado fala em "tempo em dias até o defeito", mas os dados são os mesmos números da base de defeitos da Poisson.
- **Slide 2 do pptx:** lista um item "Logit" separado da logística, sem conteúdo correspondente.
