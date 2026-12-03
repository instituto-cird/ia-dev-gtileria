# Lab 1 · Decisión

> **Nota de configuración:** `Durante las pruebas que realice, el modelo principal u original de 'nube-grande' presento cortes por tiempo de espera muy prologando (Readtimeout). por lo que reemplace en 'lab1/modelos.toml' por la alternativa sugeriada en el moodle: 'nvidia/nemotron-3.5-super-vl:free'.


## 1. Tabla de resultados

| Configuración | Aciertos | Inválidas | Tokens | Segundos | Costo estimado (USD) |
|---|---|---|---|---|---|
| cascada-armada | 20/20 | 0 | 17851 | 178.3 | 0.0 |
| nube-chico | 20/20 | 0 | 14000 | 122.1 | 0.0 |
| nube-grande | 20/20 | 0 | 9573 | 188.0 | 0.0 |

## 2. Gráfico

![Aciertos contra gasto](resultados/grafico.svg)


EN el gráfico las tres configuraciones alcanzan el máximo de 20/20 aciertos con 0.0 USD de gasto porque se utilizan modelos gratuitos. EL modelo grande queda más a la izquierda porque es el que menos consumio. Analizando la eficiencia con respecto al costo, 'nube-grande' consumio menos tokens (9573) frente a los (14.000) de 'nube-chico'. La configuración más rápida fue 'nube-chico' (122.1 s) contra los (188.0 s) de 'nube-grande'. 

## 3. Casos importantes

- Reclamo R18: Los dos modelos clasificaron bien como error_tecnico. Pero como es un caso con ambiguedad intencional, nube_chico respondio con confianza baja (utilizo 969 tokens), y nube_grande con confianza=alta pero solo utilizo 626 tokens de salida.

- Reclamo R19: Los dos modelos acertaron la categoria 'consulta'. Aunque, nube-chico marcó confianza=baja y utilizo 1.569 tokens, provocando que escalara a 'nube-grande', que confirmo 'consulta' pero con confianza=alta y solo 394 tokens.

## 4. Regla de ruteo de modelos

| Tarea | Modelo o configuración | Por qué se elige | Riesgo y privacidad | Cuándo escalar |
|---|---|---|---|---|
| Clasificación de reclamos de LegacyPy de manera automática y en cinco categorías:  (`cobro_duplicado`, `reembolso_pendiente`, `sospecha_fraude`, `consulta`, `error_tecnico`) | `cascada` (`liquid/lfm-3-1.7b:free` como primer filtro y `nvidia/nemotron-3.5-super-vl:free` como respaldo) | Mantiene 20/20 aciertos y 0 inválidas, resuelve 13/20 con el modelo chico y deja el modelo grande solo para los 7 casos donde el chico duda. | Los textos de reclamos pueden tener datos personales o financieros e clientes. | Cuando la respuesta del modelo chico no pasa (respuesta 'INVALIDA'), cuando declare `confianza = baja`. |

## 5. Lo que el chequeo no verifica

En la evaluación de estos 20 reclamos no hubo ningún caso de error con confianza alta (ambos 20/20 aciertos) detectado tanto por nube-chico, como por nube-alto. No hubo error porque los reclamos fueron clasificados correctamente y en los 7 casos donde nube-chico dudo, el propio modelo declaró confianza = baja en lugar de equivocarse con alta.

¿Qué chequeo mejor se podría usar?

Identificar palabras clave que indican una señal crítica en el reclamo ('tarjeta clonada','no reconozco este cargo') obligando a que se lo determine en la categoría 'sospecha_fraude'.

