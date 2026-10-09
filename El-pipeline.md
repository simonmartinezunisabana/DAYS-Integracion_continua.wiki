# El pipeline (`.github/workflows/ci.yml`)

El archivo define un workflow llamado **CI** con un único job, `Build, pruebas y cobertura`. Cada bloque cumple un papel:

| Bloque | Qué hace, con mis palabras |
|---|---|
| `on: push` | Dispara el pipeline en cada push a cualquier rama, así el error se detecta justo después de introducirlo. |
| `on: pull_request` (rama `main`) | Lo dispara también en cada Pull Request hacia `main`; es el check que el ruleset exige antes de permitir el merge. |
| `on: workflow_dispatch` | Permite lanzarlo a mano desde la pestaña Actions. |
| `permissions: contents: read` | Mínimo privilegio: el pipeline solo puede leer el código, no modificarlo. |
| `runs-on: ubuntu-latest` | El job corre en una máquina virtual nueva y limpia en cada ejecución; nada queda instalado de una corrida a otra, por eso el resultado es reproducible. |
| `actions/checkout@v7` | Descarga el código del commit que disparó el pipeline. |
| `actions/setup-java@v6` con `cache: maven` | Instala Java 17 (Temurin) y guarda las dependencias de Maven entre ejecuciones para que el build sea más rápido. |
| `mvn -B verify` | Compila, ejecuta las pruebas, genera el reporte JaCoCo y **verifica el umbral de cobertura**. Si algo falla, el paso falla y el pipeline queda en rojo. |
| `Resumen de cobertura` (`if: always()`) | Lee `jacoco.csv` y escribe el porcentaje de cobertura de líneas en el resumen de la ejecución (`GITHUB_STEP_SUMMARY`). |
| `actions/upload-artifact@v7` (`if: always()`) | Publica `target/surefire-reports/` y `target/site/jacoco/` como artefacto `reportes`, **incluso si el build falló**, para poder revisar la causa. |

## ¿Dónde vive el umbral?

En el `pom.xml`, en la propiedad `jacoco.cobertura.minima = 0.80`, aplicada por el goal `jacoco:check` de la fase `verify`. No está en el YAML: así el resultado es el mismo en mi máquina y en el servidor de CI.

<img width="589" height="292" alt="Captura de pantalla 2026-10-09 144400" src="https://github.com/user-attachments/assets/6539ec06-41f8-4007-9705-2039165e4168" />
<img width="577" height="239" alt="Captura de pantalla 2026-10-09 144417" src="https://github.com/user-attachments/assets/5c4bc108-39d1-440f-9630-c8b27e1243a7" />
<img width="580" height="194" alt="Captura de pantalla 2026-10-09 144425" src="https://github.com/user-attachments/assets/583ffb49-600f-451b-b5c7-45748767da86" />
