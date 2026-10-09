# Cobertura

## Reporte JaCoCo
<img width="959" height="434" alt="Captura de pantalla 2026-10-09 142312" src="https://github.com/user-attachments/assets/b6d5dd6e-d590-472c-836f-df09e4dd0bef" />
<img width="959" height="160" alt="image" src="https://github.com/user-attachments/assets/b01a09c1-40ba-4000-9d45-aace32ca833b" />

Reporte descargado del artefacto `reportes` y abierto en `target/site/jacoco/index.html`.

## Cómo recuperé el verde
El umbral **no se tocó**: sigue en `0.80` en el `pom.xml`. Escribí `ConceptoTest` con pruebas que **verifican resultados**, no solo ejecutan código:

- `@ParameterizedTest` con `assertEquals` para cada rango de `concepto()`.
- **Valores límite:** 4.5, 4.0 y 3.0, y el valor justo por debajo de cada uno (4.4, 3.9, 2.9), donde se esconden los errores `>=` vs `>`.
- `assertThrows(IllegalArgumentException)` para entradas fuera de rango (5.1 y −0.1).

## ¿Por qué 97 % y no 100 %?
La línea `return 0.0` dentro de `notaNecesariaTercerCorte` es inalcanzable: el numerador mínimo posible es `3.0 − 0.3·5 − 0.3·5 = 0`, nunca negativo. Es código defensivo que ninguna entrada válida puede ejecutar; forzar el 100 % no aportaría valor.