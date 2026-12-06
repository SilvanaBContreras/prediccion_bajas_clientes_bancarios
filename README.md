# Quién se va y por qué: predicción y perfiles de bajas en un banco

Un banco pierde clientes premium todos los meses y solo puede llamar a algunos para retenerlos. Este repositorio reúne dos análisis sobre los mismos datos: un modelo que anticipa quién va a dar de baja su paquete, para decidir a quién contactar, y un estudio de perfiles que muestra quiénes son los que se van y cómo cambia su comportamiento en los meses previos.

Los datos son reales: un panel mensual de 4,88 millones de registros y 154 variables, de enero de 2019 a septiembre de 2021. Están anonimizados y no pueden difundirse, por eso acá hay solo código.

## Predicción de bajas

**El desafío de los datos**

- Variables enteras en cero en meses puntuales, tratadas como faltantes.
- Una variable que cambia de significado desde octubre de 2020.
- Montos inconsistentes con sus cantidades y efecto de la inflación sobre todas las variables monetarias.

**Método**

- Limpieza y corrección por inflación, rankings, lags, deltas, tendencias de 3 y 6 meses y variables construidas a partir de hojas de Random Forest.
- LightGBM con undersampling y pesos por antigüedad del dato.
- Cuatro modelos entrenados con 30 a 100 semillas cada uno y un ensamble final.

**Resultado:** aplicar el modelo a la campaña de retención daría una ganancia estimada de 410 millones de pesos. Tercer puesto entre 70 participantes en la competencia de la materia.

Video: https://youtu.be/TA2vhRA_cMY

## Perfiles de quienes se van

3.938 clientes premium que se dieron de baja entre marzo y junio de 2021, agrupados con un Random Forest no supervisado (proximidad entre clientes, 10.000 árboles) y clustering jerárquico. La elección de tres perfiles se sostuvo al comparar distintos cortes y al repetir el análisis con otro período. Cada perfil se leyó con su historia de los cinco meses previos a la baja y tiene su propia propuesta de retención.

Video: https://youtu.be/JtgwtCmxHS4

## Estructura

| Carpeta | Contenido |
|---|---|
| `prediccion/` | Los cuatro modelos (`modelo_wfz*.ipynb`) y el ensamble que genera la lista final de clientes a contactar (`ensamble_final.ipynb`) |
| `perfiles/` | El análisis de perfiles (`perfiles_bajas_marzo_junio_2021.ipynb`) |

Los notebooks están en R y conservan comentadas algunas pruebas, para documentar lo explorado.

## Contexto

Trabajo de desarrollo de modelos, análisis y predicción en competencia, realizado en la materia Data Mining en Economía y Finanzas, dirigida por Gustavo Denicolay, Maestría en Ciencia de Datos e IA, Facultad de Ciencias Exactas y Naturales, Universidad de Buenos Aires (2025).

## Contacto

Silvana Contreras, silvanabeatrizcontreras@gmail.com
