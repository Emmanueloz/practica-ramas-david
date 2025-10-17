# Proyecto de Práctica - Gestión de Ramas
- Finalizo: el desarrollo de validacion y saludo

**Flujo de trabajo**

```sh
 327  git clone https://github.com/Emmanueloz/practica-ramas-david practica-ramas-david
 328  cd practica-ramas-david
 329  echo "# Proyecto de Práctica - Gestión de Ramas" > README.md
 330  git add README.md
 331  git commit -m "Commit inicial: estructura base del proyecto"
 332  git push origin main
 333  git checkout -b desarrollo
 334  echo "function saludar() { return 'Hola Mundo'; }"> funciones.js
 335  echo "function validarEmail (email) { return email.includes('@'); }" >> funciones.js
 336  git add .
 337  git commit -m "feat: añadir función de saludo básica"
 338  git checkout -b feature/validacion
 339  git checkout desarrollo
 340  git merge feature/validacion
 341  git checkout -b respaldo-151025-DE
 342  echo "## Respaldo $(date +%d/%m/%Y)" >> README.md
 343  echo "- Rama: respaldo-151025-DE" >> README.md
 344  echo "- Contiene: desarrollo hasta función de validación" >> README.md
 345  git add README.md
 346  git commit -m "chore: respaldo 151025-DE"
 347  git push -u origin respaldo-151025-DE
 348  git checkout main
 349  git add funciones.js
 350  git commit -m "feat: cambio en funciones"
 351  git push origin main
 352  git checkout desarrollo
 353  git merge main
 354  git add funciones.js
 355  git commit -m "fix: resolver conflicto en fusión"
 356  git branch -d feature/validacion
 357  git add README.md
 358  git commit -m "chore: Actualizar flujo en el readme"
 359  git push origin desarrollo
 360  history > historial-comandos.txt
```