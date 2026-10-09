# Rama protegida

## Ruleset
- **Nombre:** `proteger-main` — **Enforcement status:** Active
- **Target:** rama por defecto (`main`)
- **Reglas activas (4):** entre ellas, *Require a pull request before merging* y *Require status checks to pass* con el check **`Build, pruebas y cobertura`**.

<img width="959" height="509" alt="Captura de pantalla 2026-10-09 143645" src="https://github.com/user-attachments/assets/7ec6dce3-6c58-4139-be93-b47ce6379d3e" />
<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/5e4b08c9-d9b6-4276-a19f-c82766945240" />

## Pull Request bloqueado
Creé la rama `prueba-bloqueo` rompiendo una aserción de `CalculadoraNotasTest` a propósito y abrí el **PR #1** hacia `main`.
<img width="959" height="511" alt="Captura de pantalla 2026-10-09 143546" src="https://github.com/user-attachments/assets/d9390449-3db7-4169-8d0b-f95980e6c89c" />
<img width="959" height="424" alt="Captura de pantalla 2026-10-09 143616" src="https://github.com/user-attachments/assets/f8149267-3203-404b-b0a8-d59c1f82183f" />


El check `CI / Build, pruebas y cobertura` quedó en rojo y el botón de merge, deshabilitado: el ruleset impidió integrar un cambio que rompe el build. Dejé el PR sin mergear.