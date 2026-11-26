# Optimización de portafolios de activos colombianos

Este proyecto de análisis financiero incorpora el modelo de **media-varianza de Markowitz** con el histórico de precios y rendimientos de activos de la BVC en **Python**. 
El proyecto incorpora visualización de series históricas, un modelo matricial de referencia y un **dashboard interactivo** para seleccionar activos y optimizar sus participaciones.

### Autor: Juan Pablo Lozano

## Visualización

### Precios históricos

<p align="center">
  <img src="assets/images/precios_historicos.png" width="750" alt="Precios históricos">
</p>

### Variaciones diarias

<p align="center">
  <img src="assets/images/rendimientos_diarios.png" width="750" alt="Rendimientos diarios">ñ
</p>

Ambas figuras muestran las series individuales por activo y destacan el **máximo en verde** y el **mínimo en rojo**. Se exportan automáticamente al ejecutar el notebook de visualización.


## Dashboard de optimización

El dashboard permite seleccionar activos, establecer restricciones y visualizar las participaciones óptimas, el rendimiento esperado y la volatilidad. 

#### *"Es necesario descargar y ejecutar el proyecto de manera local para interactuar con el dashboard"*

| Objetivo | Formulación | Restricciones |
|---|---|---|
| **Minimizar riesgo** | Minimizar la varianza del portafolio | Pesos no negativos; suma de pesos igual a 100 % |
| **Maximizar rendimiento** | Maximizar el rendimiento medio histórico | Pesos no negativos; mínimos y máximos individuales; suma de pesos igual a 100 % |

![Dashboard interactivo de Markowitz](assets/images/dashboard_optimizacion.png)


## Fuentes
### API Yahoo Finance
Los precios históricos se han trabajado principalmente a partir de **Yahoo Finance**, con revisión de cobertura, fechas de negociación y posibles inconsistencias.


