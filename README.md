# Ticks_model
Modeling ticks infections

![Diagrama de garrapatas](diagrama_garrapatas.png)

## Modelo estocástico sobre un hospedero

El modelo describe la dinámica de transmisión de un virus
entre garrapatas que se encuentran sobre un mismo hospedero
(vaca), considerando tres procesos principales: adhesión,
infección y desprendimiento.

### Variables del modelo

| Variable | Descripción |
| :---: | --- |
| $k$ | Índice del paso temporal actual. |
| $t_k$ | Instante de tiempo correspondiente al paso $k$. |
| $S_k$ | Número de garrapatas susceptibles sobre el hospedero. |
| $I_k$ | Número de garrapatas infectadas sobre el hospedero. |
| $X_{k+1}$ | Número total de nuevas garrapatas que se adhieren al hospedero. |
| $W_{k+1}$ | Número de garrapatas susceptibles que se adhieren al hospedero. |
| $Z_{k+1}$ | Número de garrapatas infectadas que se adhieren al hospedero. |
| $V_{k+1}$ | Número de garrapatas susceptibles que se infectan sobre el hospedero. |
| $U_{1,k+1}$ | Número de garrapatas susceptibles que se desprenden del hospedero. |
| $U_{2,k+1}$ | Número de garrapatas infectadas que se desprenden del hospedero. |

### Parámetros del modelo

| Parámetro | Descripción |
| :---: | --- |
| $\lambda$ | Número promedio de garrapatas que se adhieren al hospedero por paso temporal. |
| $q$ | Proporción de garrapatas infectadas entre las que buscan un hospedero. |
| $\pi$ | Probabilidad de transmisión del virus entre una garrapata infectada y una susceptible sobre el mismo hospedero. |
| $\nu$ | Probabilidad de que una garrapata se desprenda del hospedero durante un paso temporal. |
| $M$ | Número promedio de garrapatas sobre un hospedero en estado estacionario. |
| $\tau^{-1}$ | Tiempo promedio de permanencia de una garrapata sobre el hospedero. |

### Supuestos del modelo

- La transmisión del virus ocurre únicamente entre
  garrapatas que se encuentran sobre el mismo hospedero.
- Las garrapatas infectadas no se recuperan.
- Las garrapatas pueden llegar al hospedero siendo
  susceptibles o estando previamente infectadas.
- Las garrapatas susceptibles e infectadas tienen la
  misma probabilidad de desprendimiento.
- Los procesos de adhesión, infección y desprendimiento
  tienen un comportamiento estocástico.
