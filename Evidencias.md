# Evidencias

Todas las ejecuciones están en la pestaña **Actions** del repositorio.

| # | Qué se hizo | Resultado | Causa / dato clave |
|---|---|---|---|
| 1 | Paso 2: primer pipeline (`integrantes.txt`) | 🟢 Verde | 11 pruebas, cobertura 100 % (16 de 16 líneas), 21 s. |
| 2 | Paso 3, Red: solo `NotaNecesariaTest` | 🔴 Rojo | Falla en `testCompile`: `cannot find symbol` (el método `notaNecesariaTercerCorte` no existe). |
| 3 | Paso 3, variante: esqueleto `return 0` | 🔴 Rojo | Compila; falla en `test`: 16 pruebas, 4 fallos (`expected <3.0> but was <0.0>`, etc.). |
| 4 | Paso 3, Green: implementación | 🟢 Verde | Todas las pruebas pasan. |
| 5 | Paso 4: método `concepto()` sin pruebas | 🔴 Rojo | Pruebas pasan, pero `Rule violated ... lines covered ratio is 0.72, but expected minimum is 0.80` (72.7 %, 24 de 33 líneas). |
| 6 | Paso 4: `ConceptoTest` con aserciones | 🟢 Verde | Cobertura 97.0 % (32 de 33 líneas). |

## Ejecución 1 — Primer pipeline en verde
<img width="959" height="430" alt="Captura de pantalla 2026-10-09 140328" src="https://github.com/user-attachments/assets/ea0f5b46-d96c-47c7-a68d-5aaf02cbae6e" />
<img width="683" height="343" alt="Captura de pantalla 2026-10-09 140343" src="https://github.com/user-attachments/assets/e4340794-bcf6-46ea-a3ac-655fa6cb5320" />

El job pasó por todos los pasos (checkout, Java, `mvn verify`, resumen, artefacto). El resumen muestra la cobertura de líneas y el artefacto `reportes` contiene el HTML de JaCoCo.

## Ejecuciones 2 y 3 — TDD: fase Red
**Commit con solo la prueba** (`NotaNecesariaTest`):
<img width="959" height="296" alt="Captura de pantalla 2026-10-09 140706" src="https://github.com/user-attachments/assets/87e373d9-05f8-4dc8-a015-193ad599d2a6" />
<img width="650" height="380" alt="Captura de pantalla 2026-10-09 140720" src="https://github.com/user-attachments/assets/963a137f-9208-4cea-b13c-d49798c5dbab" />

El log muestra `maven-compiler-plugin:testCompile ... Compilation failure ... cannot find symbol: method notaNecesariaTercerCorte(double,double)`. Ni siquiera llegan a ejecutarse pruebas.

**Variante con el método vacío** (`return 0`):
<img width="959" height="452" alt="Captura de pantalla 2026-10-09 141059" src="https://github.com/user-attachments/assets/0f650cbd-272c-4374-9a40-ec6b4f797e8b" />

Ahora compila y las pruebas corren, pero fallan 4 de las 5 nuevas (`expected <3.0>`, `<4.5>`, `<2.8>` y la que esperaba `IllegalStateException`). El caso `5.0, 5.0 → 0.0` pasa por casualidad porque el esqueleto devuelve 0.

| | Rojo por compilación | Rojo por pruebas fallidas |
|---|---|---|
| Fase de Maven que falla | `testCompile` | `test` (Surefire) |
| Mensaje | `cannot find symbol` | `expected <X> but was <0.0>` |
| ¿Corren las pruebas? | No | Sí |
| Indica | El código no existe | El código existe pero se comporta mal |

## Ejecución 4 — TDD: fase Green
<img width="959" height="509" alt="Captura de pantalla 2026-10-09 141609" src="https://github.com/user-attachments/assets/41bc0e79-05e5-4f35-8cb5-9f219e66eeec" />

La implementación calcula `(3.0 − 0.3·corte1 − 0.3·corte2) / 0.4` con `BigDecimal`, redondeada hacia arriba a una décima (`RoundingMode.CEILING`). Lanza `IllegalStateException` si el resultado supera 5.0 y valida las entradas igual que `calcularDefinitiva`.

## Ejecución 5 — Rojo por cobertura
<img width="959" height="470" alt="Captura de pantalla 2026-10-09 141853" src="https://github.com/user-attachments/assets/c5440c2e-35e7-4974-9c58-e58cdf5d9e35" />
<img width="692" height="486" alt="Captura de pantalla 2026-10-09 141909" src="https://github.com/user-attachments/assets/f532078a-0cdf-4258-8780-3c37d51e8355" />
<img width="959" height="267" alt="Captura de pantalla 2026-10-09 142000" src="https://github.com/user-attachments/assets/cdda3ce2-3d0a-424f-925b-885faea3de5d" />

Agregué `concepto()` sin pruebas. **Todas las pruebas pasaron**, pero el build falló porque JaCoCo `check` detectó cobertura por debajo del 80 %. Es un rojo distinto a los anteriores: el código funciona, pero no está suficientemente verificado.

## Ejecución 6 — Verde recuperado
<img width="959" height="434" alt="Captura de pantalla 2026-10-09 142312" src="https://github.com/user-attachments/assets/3c0273b5-dba3-4e64-b8fc-fdc5913c1fb3" />

Escribí `ConceptoTest` (ver [Cobertura](Cobertura)).