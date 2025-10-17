# LUIS-ALEJANDRO# Laboratorio básico

Este laboratorio contiene ejercicios introductorios para la asignatura de ingeniería básica.  
Incluye código de ejemplo, instrucciones para ejecutar las tareas y pruebas básicas.
cd /workspaces/LUIS-ALEJANDRO/laboratorio_basico

# Inicializar repo si aún no existe
git init
git branch -M main

# Agregar y commitear
git add .
git commit -m "Versión inicial del laboratorio básico"

# Opción A (recomendada si tienes gh CLI y estás autenticado):
# Crea el repo en GitHub y hace push automáticamente (reemplaza tuusuario)
gh repo create tuusuario/intro-ingenieria-basico --public --source=. --remote=origin --push

# Opción B (si prefieres crear el repo en GitHub manualmente y luego conectar):
git remote add origin https://github.com/tuusuario/intro-ingenieria-basico.git
git push -u origin main comando a ejecutar en la terminal

Comandos a ejecutar en la terminal (desde el contenedor/devcontainer):

````bash
cd /workspaces/LUIS-ALEJANDRO/laboratorio_basico

# Inicializar repo si aún no existe
git init
git branch -M main

# Agregar y commitear
git add .
git commit -m "Versión inicial del laboratorio básico"

# Opción A (recomendada si tienes gh CLI y estás autenticado):
# Crea el repo en GitHub y hace push automáticamente (reemplaza tuusuario)
gh repo create tuusuario/intro-ingenieria-basico --public --source=. --remote=origin --push

# Opción B (si prefieres crear el repo en GitHub manualmente y luego conectar):
git remote add origin https://github.com/tuusuario/intro-ingenieria-basico.git
git push -u origin main
