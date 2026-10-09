# Taller de Integración Continua — Calculadora de notas

**Curso:** Diseño y Arquitectura de Software — Universidad de La Sabana
**Repositorio:** https://github.com/simonmartinezunisabana/DAYS-Integracion_continua

## Integrantes

| Nombre | Correo institucional |
|---|---|
| Simón Martínez | simonmaga@unisabana.edu.co |

## Propósito

Configurar un pipeline de Integración Continua con **GitHub Actions** sobre un proyecto **Java + Maven** que, en cada commit, compila, ejecuta las pruebas (JUnit), verifica una cobertura mínima del **80 %** con JaCoCo y publica los reportes. Además, la rama `main` queda protegida con un ruleset: ningún cambio llega a `main` sin Pull Request y sin el pipeline en verde.

## Contenido

1. [El pipeline](El-pipeline)
2. [Evidencias](Evidencias)
3. [Cobertura](Cobertura)
4. [Rama protegida](Rama-protegida)
5. [Reflexión final](Reflexión-final)