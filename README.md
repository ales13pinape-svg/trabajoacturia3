# 🧓 Riesgo de longevidad: pronóstico de mortalidad con Lee-Carter y valuación de rentas vitalicias

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-0.15-blueviolet)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)
![Tema](https://img.shields.io/badge/tema-actuar%C3%ADa%20de%20vida-green)
![Modelo](https://img.shields.io/badge/modelo-Lee--Carter-informational)

Modelación y pronóstico de la **mortalidad por edad** con el modelo **Lee-Carter** (SVD + serie de tiempo del índice de mortalidad), validación fuera de muestra y **cuantificación del riesgo de longevidad** en el valor presente actuarial de una **renta vitalicia**.

> Proyecto de la Facultad de Actuaría y Ciencia de Datos, UMSNH · **Autor:** Alessandro Pérez Piña

---

## 🧾 Resumen ejecutivo

| | |
| --- | --- |
| **Problema** | Quien vende rentas vitalicias o administra pensiones asume el riesgo de que los pensionados vivan más de lo previsto. Con una tabla de mortalidad *estática* y una mortalidad que sigue bajando, la reserva queda subestimada. |
| **Solución** | Modelo **Lee-Carter** estimado por SVD, con el índice de mortalidad $k_t$ modelado como **paseo aleatorio con deriva** y simulación de 1,000 trayectorias; valuación de rentas con tabla **dinámica por cohorte** frente a tabla estática. |
| **Producto** | Cuaderno de Jupyter reproducible (semilla fija, rutas relativas, datos incluidos) con 6 figuras. |
| **Resultado** | Ignorar la mejora futura de mortalidad **subestima en 5.67 %** el valor de una renta vitalicia a los 65 años ($i=3\,\%$); para una cartera hipotética de 1,000 pensionados equivale a **74.2 millones** de reserva adicional. |
| **Herramientas** | Python, `numpy`, `pandas`, `scipy`, `statsmodels`, `matplotlib` |

📚 **Documento teórico y metodológico:** [`docs/marco_teorico.md`](docs/marco_teorico.md) (el porqué, el para qué y el cómo).

---

## 🔍 Principales resultados

| Resultado | Evidencia |
| --- | --- |
| Un factor basta | El primer componente de la SVD explica **93.06 %** de la variación de $\ln m_{x,t}$ |
| Validación (entrena 1961-2001, prueba 2002-2011) | Desde el 3.er año de pronóstico gana Lee-Carter; al año 10 el RMSE de $\ln m$ es **0.227 frente a 0.315** de la tabla estática (a 1-2 años la estática es ligeramente mejor) |
| Esperanza de vida 2011 | Observada 79.05 · Lee-Carter 77.76 (error −1.28) · estática 75.95 (error −3.10). El modelo **subestima** la mejora real |
| Proyección | $e_0$: 79.05 (2011) → 82.51 (2030) → 86.74 (2061); $e_{65}$: 18.43 → 23.72 |
| Renta vitalicia a los 65 años, $i=3\,\%$ | Estática **13.088** · dinámica **13.831** (+5.67 %) |
| Sensibilidad | Mayor a menor edad (+6.57 % a los 60; +4.55 % a los 70) y a menor interés (+6.26 % con 2 %; +5.15 % con 4 %) |
| Simulación | La renta dinámica supera a la estática en **99.6 %** de las trayectorias (P5 = 13.327; P95 = 14.268) |
| Cartera hipotética (1,000 pensionados, 100,000 u.m. anuales) | Reserva estática 1,308.8 millones · dinámica 1,383.1 millones · **+74.2 millones** |
| Robustez | Con ARIMA(1,1,0) en lugar del paseo aleatorio, la renta vale 0.2 % menos |

![Parámetros del modelo](figures/02_parametros_lee_carter.png)

![Validación fuera de muestra](figures/04_validacion_fuera_de_muestra.png)

![Proyección de la esperanza de vida](figures/05_proyeccion_esperanza_de_vida.png)

![Valuación de rentas vitalicias](figures/06_renta_vitalicia.png)

---

## 🧰 Requisitos técnicos

| Componente | Versión con la que se probó |
| --- | --- |
| Python | 3.12 (se espera compatibilidad con 3.10 o superior) |
| numpy | 2.5 |
| pandas | 3.0 |
| scipy | 1.18 |
| statsmodels | 0.15 |
| matplotlib | 3.11 |
| JupyterLab / ipykernel | 4.x / 6.x o superior |

Las dependencias están en [`requirements.txt`](requirements.txt) con versiones mínimas.

---

## ▶️ Guía paso a paso

1. **Clona el repositorio**
   ```bash
   git clone https://github.com/<tu-usuario>/longevidad-lee-carter-rentas-vitalicias.git
   cd longevidad-lee-carter-rentas-vitalicias
   ```
2. **Crea y activa un entorno virtual** (recomendado)
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # En Windows: .venv\Scripts\activate
   ```
3. **Instala las dependencias**
   ```bash
   pip install -r requirements.txt
   ```
4. **Abre el cuaderno**
   ```bash
   jupyter lab notebooks/lee_carter_longevidad.ipynb
   ```
5. **Ejecuta todo:** menú *Run → Run All Cells*. El cuaderno lee `data/mortalidad_hombres_inglaterra_gales_1961_2011.csv` con **ruta relativa** y guarda las figuras en `figures/`. Tarda alrededor de 10 segundos.

**Verificación rápida (la semilla está fija, así que los resultados son reproducibles):**

* Sección 2: varianza explicada por el primer componente = **93.06 %**.
* Sección 4: esperanza de vida observada en 2011 = **79.05** años.
* Sección 6: renta a los 65 años con $i=3\,\%$: estática **13.088**, dinámica **13.831**.

### Ejecutar sin instalar nada (Google Colab)

Abre una libreta nueva y ejecuta en una celda: `!git clone https://github.com/<tu-usuario>/longevidad-lee-carter-rentas-vitalicias.git` y en otra `%cd longevidad-lee-carter-rentas-vitalicias/notebooks`; luego abre y ejecuta `lee_carter_longevidad.ipynb`. Colab ya incluye las librerías necesarias.

---

## 📊 Datos

| Archivo | Descripción |
| --- | --- |
| [`data/mortalidad_hombres_inglaterra_gales_1961_2011.csv`](data/mortalidad_hombres_inglaterra_gales_1961_2011.csv) | Defunciones y exposición al riesgo de **hombres de Inglaterra y Gales**, edades 0 a 100 (100 = grupo abierto 100+), años 1961 a 2011: **5,151 filas**, sin nulos. Columnas: `anio`, `edad`, `defunciones`, `exposicion`. |

* **Procedencia:** *Human Mortality Database* (HMD), tomada del objeto `EWMaleData` del paquete de R **StMoMo** (extracción de la HMD del 5 de noviembre de 2014). Cita requerida: *Human Mortality Database. University of California, Berkeley, y Max Planck Institute for Demographic Research. <https://www.mortality.org>*.
* **Uso y redistribución:** se incluye un extracto pequeño (≈ 110 KB) con fines académicos y con su atribución. Revisa las condiciones de uso de la HMD en mortality.org; si prefieres no redistribuirlo, descarga los datos desde la HMD (registro gratuito) y guárdalos con el mismo formato.
* **Adaptarlo a otra población (por ejemplo, México):** reemplaza el CSV por uno con las mismas cuatro columnas (defunciones y exposición por edad simple y año). El resto del cuaderno no requiere cambios si el rango de edades es 0 a 100.

---

## 📁 Estructura del repositorio

```text
longevidad-lee-carter-rentas-vitalicias/
├── README.md                                                   # Este archivo
├── requirements.txt                                            # Dependencias
├── data/
│   └── mortalidad_hombres_inglaterra_gales_1961_2011.csv       # Insumo de datos
├── docs/
│   └── marco_teorico.md                                        # Documento teórico y metodológico
├── notebooks/
│   └── lee_carter_longevidad.ipynb                             # Producto principal (con salidas guardadas)
└── figures/                                                    # Figuras generadas por el cuaderno
```

---

## 🧪 Contenido del cuaderno

1. Datos y exploración
2. Estimación del modelo Lee-Carter por SVD (con reajuste de $k_t$)
3. Serie de tiempo del índice $k_t$: paseo aleatorio con deriva, contraste ARIMA y simulación
4. Validación fuera de muestra frente a una tabla estática
5. Proyección de la esperanza de vida a 2061
6. Valuación de rentas vitalicias: tabla estática vs. dinámica, sensibilidad, cartera hipotética y robustez
7. Conclusiones y limitaciones

---

## ⚠️ Alcance y limitaciones

* Datos de **Inglaterra y Gales, solo hombres**: demuestran el método, pero no sirven para valuar una cartera mexicana sin recalibrar.
* La simulación mide el riesgo **sistemático** de longevidad; no incluye el riesgo idiosincrático ni el riesgo de tasa de interés (tasa técnica constante).
* Deriva constante a 50 años y un solo factor: no se contemplan cambios de régimen ni efecto de cohorte.
* El modelo **subestimó** la mejora de mortalidad de 2002-2011 en la validación.

Detalle completo en [`docs/marco_teorico.md`](docs/marco_teorico.md).

---

## 🙏 Créditos y fuentes

* Datos: Human Mortality Database, vía el paquete StMoMo (Villegas, Kaishev y Millossovich, 2018).
* Metodología: Lee y Carter (1992); Booth, Maindonald y Smith (2002); Brouhns, Denuit y Vermunt (2002); Dickson, Hardy y Waters (2013). Lista completa en [`docs/marco_teorico.md`](docs/marco_teorico.md).

---

## 👤 Autor

**Alessandro Pérez Piña**
Facultad de Actuaría y Ciencia de Datos, Universidad Michoacana de San Nicolás de Hidalgo
