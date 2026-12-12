# Marco teórico y metodológico: riesgo de longevidad, modelo Lee-Carter y valuación de rentas vitalicias

**Autor:** Alessandro Pérez Piña · Facultad de Actuaría y Ciencia de Datos, UMSNH

---

## 1. ¿Por qué? Problemática y contexto

Las aseguradoras que venden **rentas vitalicias** y los fondos de **pensiones** prometen pagos que duran toda la vida del beneficiario. El valor de esa promesa depende de cuánto vivirán los pensionados, y la mortalidad **no es estable**: en la mayoría de los países desarrollados ha bajado de forma sostenida durante décadas. Si la reserva se calcula con una tabla de mortalidad *estática* (por ejemplo, la del último año observado), cada generación vivirá en promedio más de lo que la tabla supone y la reserva quedará **subestimada**.

A este riesgo se le llama **riesgo de longevidad**. Tiene dos rasgos que lo hacen especialmente relevante para el actuario:

1. Es **sistemático**: afecta a toda la cartera al mismo tiempo, por lo que **no se diversifica** aumentando el número de asegurados (Pitacco et al., 2009).
2. Es de **largo plazo**: un error pequeño en la tendencia de mortalidad se acumula durante 30 o 40 años de pagos.

La pregunta de investigación es: *¿cómo pronosticar la mortalidad por edad con un método estadístico estándar, validarlo y medir cuánto cambia el valor de una renta vitalicia si se incorpora la mejora futura de la mortalidad?*

## 2. ¿Para qué? Objetivo e impacto

**Objetivo general.** Pronosticar la mortalidad por edad con el modelo Lee-Carter y cuantificar el efecto de la mejora de mortalidad en el valor presente actuarial de una renta vitalicia.

**Objetivos específicos.**

1. Estimar el modelo Lee-Carter con datos observados de defunciones y exposición (1961-2011, edades 0-100).
2. Modelar el índice de mortalidad $k_t$ como serie de tiempo y simular trayectorias futuras con incertidumbre.
3. Validar el pronóstico **fuera de muestra** frente a una tabla estática.
4. Proyectar la esperanza de vida de periodo hasta 2061.
5. Valuar una renta vitalicia con tabla estática y con tabla dinámica por cohorte, y medir la diferencia y su variabilidad.

**Impacto.** El resultado se traduce directamente en **reservas**: la diferencia entre ambas valuaciones es la reserva adicional por longevidad, y la distribución simulada permite calibrar un margen de prudencia (por ejemplo, el percentil 95). El mismo método sirve para tarificar rentas, valuar pasivos de pensiones y evaluar coberturas de longevidad.

## 3. ¿Cómo? Fundamento teórico

### 3.1 Tasas de mortalidad y tabla de vida

Con $D_{x,t}$ las defunciones a la edad $x$ en el año $t$ y $E_{x,t}$ la **exposición al riesgo** (población a mitad de año), la **tasa central de mortalidad** es

$$ m_{x,t}=\frac{D_{x,t}}{E_{x,t}} . $$

Si la fuerza de mortalidad es constante dentro de cada año de edad, la probabilidad de morir antes de cumplir $x+1$ es $q_x=1-e^{-m_x}$. La tabla de vida con raíz $\ell_0=1$ se construye como

$$ \ell_{x+1}=\ell_x(1-q_x),\qquad L_x=\frac{\ell_x\,q_x}{m_x},\qquad T_x=\sum_{y\ge x}L_y,\qquad e_x=\frac{T_x}{\ell_x}, $$

donde $L_x$ son los años vividos entre $x$ y $x+1$ y $e_x$ la esperanza de vida a la edad $x$. El último grupo (100+) se trata como intervalo abierto, $L_{100}=\ell_{100}/m_{100}$. Una tabla calculada con las tasas de **un solo año** es una tabla de **periodo**.

### 3.2 El modelo Lee-Carter

Lee y Carter (1992) proponen

$$ \ln m_{x,t}=a_x+b_x\,k_t+\varepsilon_{x,t},\qquad \sum_x b_x=1,\quad \sum_t k_t=0 . $$

* $a_x$: nivel promedio del logaritmo de la mortalidad en la edad $x$ (la forma de la curva de mortalidad).
* $k_t$: **índice de mortalidad** del año $t$, único factor que varía en el tiempo.
* $b_x$: respuesta de la edad $x$ a cambios en $k_t$. Si $b_x>0$, la mortalidad de esa edad baja cuando $k_t$ baja.

Las restricciones son necesarias porque el modelo no es identificable: $(a_x, b_x, k_t)$ y $(a_x - c\,b_x,\; b_x,\; k_t+c)$, o la escala de $b_x$ y $k_t$, producen las mismas tasas.

### 3.3 Estimación por descomposición en valores singulares (SVD)

1. $\hat a_x=\frac1T\sum_t\ln m_{x,t}$.
2. Se forma la matriz centrada $Z_{x,t}=\ln m_{x,t}-\hat a_x$ y se descompone $Z=U\,\Sigma\,V^{\top}$.
3. El primer componente da la mejor aproximación de rango 1: $\hat b_x=\dfrac{u_{x,1}}{\sum_x u_{x,1}}$ y $\hat k_t=\sigma_1\,v_{t,1}\sum_x u_{x,1}$.
4. La **fracción de varianza explicada** es $\sigma_1^2/\sum_j\sigma_j^2$.

**Segundo paso (reajuste de $k_t$).** La SVD minimiza errores en $\ln m$, que da el mismo peso a edades con muchas y con pocas defunciones. Para corregirlo, cada $k_t$ se reajusta de modo que las defunciones del modelo igualen las observadas:

$$ \sum_x E_{x,t}\,\exp\!\left(\hat a_x+\hat b_x\,k_t\right)=\sum_x D_{x,t}, $$

ecuación en una incógnita que se resuelve numéricamente (método de Brent). Tras este paso $k_t$ ya no suma exactamente cero.

### 3.4 Serie de tiempo para $k_t$

La tendencia de $k_t$ es casi lineal, por lo que Lee y Carter lo modelan como **paseo aleatorio con deriva**:

$$ k_t=k_{t-1}+d+\epsilon_t,\qquad \epsilon_t\sim N(0,\sigma^2),\qquad \hat d=\frac{k_T-k_1}{T-1},\quad \hat\sigma^2=\widehat{\operatorname{Var}}(\Delta k_t). $$

El pronóstico a $h$ años es $\mathbb{E}[k_{T+h}]=k_T+h\,\hat d$ con varianza

$$ \operatorname{Var}(k_{T+h})=h\,\sigma^2+h^2\,\frac{\sigma^2}{T-1}, $$

donde el segundo término es la **incertidumbre de la deriva estimada**. Se contrasta con modelos ARIMA$(p,1,q)$ con deriva mediante **AIC** y **BIC** y se revisan los residuos con la prueba de **Ljung-Box**. Las tasas pronosticadas son $\hat m_{x,T+h}=\exp\!\left(\hat a_x+\hat b_x\,\hat k_{T+h}\right)$.

**Simulación.** Cada trayectoria usa una deriva $d_i\sim N(\hat d,\hat\sigma^2/(T-1))$ y choques $\epsilon\sim N(0,\hat\sigma^2)$; se obtienen así distribuciones de $e_0$, $e_{65}$ y del valor de la renta.

### 3.5 Validación del pronóstico

Se estima con datos hasta un año de corte, se pronostican los años siguientes (ya conocidos) y se mide:

* $\mathrm{RMSE}_h=\sqrt{\dfrac1{n_x}\sum_x\left(\ln\hat m_{x,T+h}-\ln m_{x,T+h}\right)^2}$ por horizonte $h$.
* El error en $e_0$ y si el valor observado cae dentro del intervalo simulado de 95 %.

La referencia de comparación es la tabla **estática**: suponer que las tasas del último año de entrenamiento no cambian.

### 3.6 Matemáticas actuariales: renta vitalicia y tablas dinámicas

La probabilidad de que una persona de edad $x_0$ sobreviva $k$ años es ${}_kp_{x_0}=\prod_{j=0}^{k-1}(1-q_{x_0+j})$. El **valor presente actuarial** de una renta vitalicia vencida de 1 anual, con tasa técnica $i$ y $v=1/(1+i)$, es

$$ a_{x_0}=\sum_{k=1}^{\omega-x_0} v^{k}\;{}_kp_{x_0} . $$

* **Tabla estática:** todas las $q_x$ son las del último año observado.
* **Tabla dinámica (por cohorte):** la edad $x_0+j$ se evalúa con la mortalidad proyectada del año $t_0+j$, es decir, $q_{x_0+j}(t_0+j)$. La persona recorre la **diagonal** de la matriz edad-año, de modo que goza de las mejoras futuras.

La **reserva** de una cartera de $N$ pensionados con renta $R$ es $N\cdot R\cdot a_{x_0}$. La diferencia entre ambas valuaciones es la **reserva adicional por longevidad**. Como la simulación varía únicamente la trayectoria de $k_t$, la distribución resultante mide el riesgo **sistemático**; el riesgo idiosincrático (muerte individual) es diversificable y no se incluye.

## 4. Metodología aplicada (paso a paso)

| Paso | Actividad | Dónde |
| ---: | --- | --- |
| 1 | Carga del CSV, pivote a matrices edad × año, verificación de calidad y exploración | Sección 1 del cuaderno |
| 2 | Estimación Lee-Carter por SVD y reajuste de $k_t$; varianza explicada y error de ajuste | Sección 2 |
| 3 | Modelación de $k_t$: paseo aleatorio con deriva, comparación ARIMA, Ljung-Box | Sección 3 |
| 4 | Simulación de 1,000 trayectorias de $k_t$ a 50 años (semilla fija) | Sección 3 |
| 5 | Validación: entrena 1961-2001, prueba 2002-2011, contra tabla estática | Sección 4 |
| 6 | Proyección de $e_0$ y $e_{65}$ de periodo a 2061 con bandas de 90 % | Sección 5 |
| 7 | Valuación de rentas vitalicias (estática vs. dinámica), sensibilidad a edad e interés, cartera hipotética y simulación | Sección 6 |
| 8 | Sensibilidad al modelo de $k_t$ (ARIMA(1,1,0)) | Sección 6 |

## 5. Resultados principales

| Resultado | Evidencia |
| --- | --- |
| Un factor basta | El primer componente de la SVD explica 93.06 % de la variación; todos los $b_x$ son positivos |
| Tendencia del índice | $k_t$ baja de 31.0 (1961) a −56.6 (2011); deriva $\hat d=-1.751$ por año, $\hat\sigma=2.300$ |
| Validación, corto plazo | A 1-2 años la tabla estática es ligeramente mejor (RMSE de $\ln m$: 0.099 frente a 0.114) |
| Validación, largo plazo | Desde el 3.er año gana Lee-Carter; al año 10: **0.227 frente a 0.315** |
| Esperanza de vida 2011 | Observada 79.05; Lee-Carter 77.76 (error −1.28); estática 75.95 (error −3.10) |
| Sesgo | Lee-Carter **subestima** la mejora de 2002-2011; el valor observado cae en el intervalo de 95 % ([75.99, 79.56]) |
| Proyección | $e_0$: 79.05 → 80.89 (2020) → 82.51 (2030) → 85.36 (2050) → 86.74 (2061); $e_{65}$: 18.43 → 23.72 |
| Renta a los 65 años ($i=3\,\%$) | Estática 13.088; dinámica 13.831; **+5.67 %** |
| Sensibilidad | +6.57 % a los 60 años; +4.55 % a los 70; +6.26 % con $i=2\,\%$ y +5.15 % con $i=4\,\%$ (a los 65) |
| Simulación (n = 1,000) | La renta dinámica supera a la estática en 99.6 % de las trayectorias; P5 = 13.327, P95 = 14.268 |
| Cartera hipotética (1,000 pensionados, 100,000 u.m. anuales) | Reserva estática 1,308.8 millones; dinámica 1,383.1 millones; **+74.2 millones**; al percentil 95, 1,426.8 millones |
| Robustez | Con ARIMA(1,1,0) con deriva la renta a los 65 años vale 13.804 (0.2 % menos) |

## 6. Limitaciones

* **Datos de Inglaterra y Gales, solo hombres:** sirven para demostrar el método, no para valuar una cartera mexicana. Para uso real hay que recalibrar con datos de la población asegurada o de fuentes oficiales.
* Un solo factor temporal y estimación por SVD; no hay efecto de cohorte ni estimación Poisson.
* **Deriva constante** durante 50 años: no se contemplan cambios de régimen ni desaceleraciones de las mejoras.
* Los residuos del paseo aleatorio muestran algo de autocorrelación (Ljung-Box, p ≈ 0.002), por lo que la incertidumbre del pronóstico podría estar mal calibrada.
* Tasa de interés técnica constante; no se modela el riesgo de inversión ni el riesgo idiosincrático.
* **Tabla cerrada a los 100 años:** la probabilidad de llegar a esa edad desde los 65 es de 1.3 % (tabla estática) y 2.6 % (dinámica). Los pagos omitidos equivalen a ≈ 0.07 % y ≈ 0.13 % del valor; al incluirlos, la brecha entre ambas valuaciones sería de 5.74 % en lugar de 5.67 %, por lo que el supuesto la subestima levemente.

## 7. Referencias

* Bowers, N. L., Gerber, H. U., Hickman, J. C., Jones, D. A. y Nesbitt, C. J. (1997). *Actuarial Mathematics* (2.ª ed.). Society of Actuaries.
* Booth, H., Maindonald, J. y Smith, L. (2002). Applying Lee-Carter under conditions of variable mortality decline. *Population Studies*, 56(3), 325-336.
* Brouhns, N., Denuit, M. y Vermunt, J. K. (2002). A Poisson log-bilinear regression approach to the construction of projected lifetables. *Insurance: Mathematics and Economics*, 31(3), 373-393.
* Cairns, A. J. G., Blake, D. y Dowd, K. (2006). A two-factor model for stochastic mortality with parameter uncertainty: theory and calibration. *Journal of Risk and Insurance*, 73(4), 687-718.
* Dickson, D. C. M., Hardy, M. R. y Waters, H. R. (2013). *Actuarial Mathematics for Life Contingent Risks* (2.ª ed.). Cambridge University Press.
* Lee, R. D. y Carter, L. R. (1992). Modeling and forecasting U.S. mortality. *Journal of the American Statistical Association*, 87(419), 659-671.
* Lee, R. y Miller, T. (2001). Evaluating the performance of the Lee-Carter method for forecasting mortality. *Demography*, 38(4), 537-549.
* Pitacco, E., Denuit, M., Haberman, S. y Olivieri, A. (2009). *Modelling Longevity Dynamics for Pensions and Annuity Business*. Oxford University Press.
* Villegas, A. M., Kaishev, V. K. y Millossovich, P. (2018). StMoMo: an R package for stochastic mortality modeling. *Journal of Statistical Software*, 84(3), 1-38.
* Human Mortality Database. University of California, Berkeley, y Max Planck Institute for Demographic Research. <https://www.mortality.org>
