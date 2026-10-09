# Reflexión final

## ¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura?
- **Por compilación:** el código no se puede ni construir (`cannot find symbol`). Falla en `testCompile`/`compile`; no se ejecuta ninguna prueba y no hay reporte de cobertura. Dice que algo **no existe o está mal escrito**.
- **Por pruebas fallidas:** compila y las pruebas corren, pero alguna aserción no se cumple (`expected <3.0> but was <0.0>`). Falla en `test`. Dice que el código **existe pero se comporta mal**.
- **Por cobertura:** compila y **todas las pruebas pasan**, pero JaCoCo `check` detecta que no hay suficiente código ejecutado por pruebas (`0.72 < 0.80`). Falla en `verify`. Dice que el código **no está suficientemente verificado**: no hay un error visible, hay una falta de cobertura.

## ¿Qué garantiza y qué no garantiza un 80 % de cobertura?
**Garantiza** que al menos el 80 % de las líneas se ejecutan durante las pruebas, y evita que código nuevo entre sin ninguna prueba.
**No garantiza** que ese código esté bien verificado: la cobertura mide qué se **ejecutó**, no qué se **comprobó**. Una prueba sin `assert` también suma cobertura, y se podría llegar al 80 % con pruebas que no verifican nada. Tampoco garantiza que se prueben los casos límite ni que no falten requisitos. Por eso las pruebas de `concepto()` incluyen aserciones y valores límite. Además, perseguir el 100 % puede ser contraproducente (como la línea inalcanzable `return 0.0`).

## ¿Por qué el umbral se define en el `pom.xml` y no en el YAML?
Porque el umbral es una regla de **calidad del proyecto**, no de la infraestructura de CI. En el `pom.xml` aplica igual al ejecutar `mvn verify` en mi máquina y en el runner: lo que pasa localmente pasa en CI y viceversa. También viaja con el código (versionado con él), no depende del proveedor (el mismo `pom.xml` funciona en GitHub Actions y GitLab CI) y se verifica automáticamente en lugar de "a ojo".

## ¿Qué tendríamos que agregarle a este pipeline para cumplir la entrega 3 del proyecto?
- Ejecutar también las **pruebas de integración** del Corte 2, además de las unitarias.
- Un umbral de cobertura del dominio de **al menos 80 %** que haga fallar el build (este taller usa 80 %).
- **Construcción de la imagen Docker** y su publicación.
- **Escaneos de seguridad** (DevSecOps): dependencias, imagen, secretos.
- **Despliegue continuo (CD)** tras un pipeline en verde en `main`.
- Mantener **caché de dependencias** (el pipeline debe tardar menos de 10 minutos) y publicar los **reportes como artefactos**.
- Reforzar la protección de `main`: PR obligatorio, **revisión aprobada por otro integrante** y checks en verde.
- Agregar el **badge de estado** del pipeline al README.

## Aprendizajes
Ver el ciclo Red → Green reflejado en el historial de Actions hace visible el TDD para todo el equipo. Los tres tipos de rojo cuentan algo diferente cada uno y los logs permiten diagnosticarlos fácilmente. La rama protegida convierte el pipeline de un aviso a una regla: ya no depende de que alguien se acuerde de mirar el resultado.