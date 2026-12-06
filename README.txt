TASKFLOW | Actividad 7 HCI
1. Abre index.html en un navegador o abre la carpeta en VS Code.
2. Prueba Inicio, Iniciar sesión (datos ficticios) y Mis tareas.
3. Para publicar, abre una terminal en esta carpeta: py -m http.server 8000 --bind 127.0.0.1
4. Instala ngrok desde https://ngrok.com/download/windows y configura el token de tu propia cuenta siguiendo https://ngrok.com/docs/start.
5. En otra terminal ejecuta ngrok http 8000. Copia el enlace HTTPS y compruébalo. Cierra el túnel cuando termines. No publiques datos personales ni tu token.
6. Sube los tres archivos de código a un repositorio GitHub y copia su enlace en el informe.
Prototipo sin servidor de autenticación ni persistencia: las tareas se reinician al recargar.
