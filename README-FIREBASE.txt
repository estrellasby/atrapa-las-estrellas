ATRAPA LAS ESTRELLAS: CUENTA Y GUARDADO EN LA NUBE

El juego guarda una copia local cada vez que atrapas una estrella. Al iniciar sesión,
también sincroniza tus estrellas y aspectos entre la laptop y el teléfono.
Para que funcione cuando la laptop esté apagada, hay que publicar esta carpeta en Firebase Hosting.

CONFIGURACIÓN (se hace una sola vez)

1. Entra a https://console.firebase.google.com/ con tu cuenta de Google y crea un proyecto.
   Puedes dejar Google Analytics apagado. El plan Spark es gratis y no pide tarjeta;
   tiene límites de uso, y el servicio puede detenerse temporalmente si se exceden.

2. En el proyecto, añade una aplicación web (icono </>) llamada “Atrapa las estrellas”.
   Firebase mostrará una configuración con apiKey, authDomain, projectId y appId.
   Copia esos cuatro valores en firebase-config.js, reemplazando los textos PEGA_AQUI.
   Esa configuración identifica la app web; no contiene tu contraseña.

3. En Authentication > Comenzar > Método de acceso, activa “Correo electrónico/Contraseña”.

4. En Firestore Database, crea la base de datos. Elige una ubicación cercana y empieza
   en modo producción. Las reglas privadas de este proyecto se publican en el paso 6.

5. En Hosting, pulsa “Comenzar” para crear el sitio de Hosting de Firebase.

6. Publica los archivos y las reglas. Puedes hacerlo de estas dos formas:

   OPCIÓN MÁS SENCILLA (sin instalar herramientas en Arch):
   - Descarga el archivo atrapa-las-estrellas-nube.zip.
   - En Firebase Console, abre Cloud Shell con el icono de terminal (>_).
   - En el menú de Cloud Shell, elige Subir archivo y sube ese ZIP.
   - Abre el Editor de Cloud Shell, abre la carpeta atrapa-las-estrellas-app y
     edita firebase-config.js: reemplaza los cuatro textos PEGA_AQUI con los valores
     apiKey, authDomain, projectId y appId que te dio Firebase. Guarda el archivo.
   - Vuelve a Cloud Shell, ejecuta estos comandos, uno por uno:

     unzip atrapa-las-estrellas-nube.zip
     cd atrapa-las-estrellas-app
     firebase deploy --project ID_DE_TU_PROYECTO --only hosting,firestore:rules

   Cloud Shell ya trae Firebase CLI y usa tu sesión de Google.

   OPCIÓN DESDE ARCH:
   Abre una terminal dentro de esta carpeta. Instala Node.js y npm si no están
   instalados. Luego ejecuta estos comandos, uno por uno:

     npx --yes firebase-tools login
     npx --yes firebase-tools deploy --project ID_DE_TU_PROYECTO --only hosting,firestore:rules

   Sustituye ID_DE_TU_PROYECTO por el projectId que copiaste en firebase-config.js.
   La primera vez, confirma abrir el navegador para iniciar sesión en Google.

Al terminar, Firebase mostrará una dirección parecida a:
https://ID_DE_TU_PROYECTO.web.app

Abre esa dirección en la laptop y el teléfono. Crea una cuenta con tu correo y contraseña
desde Cuenta. Las estrellas que ya tengas guardadas en ese navegador se copiarán a la
nueva cuenta la primera vez que inicies sesión. Después, el total se sincroniza en ambos.

IMPORTANTE
- Usa la dirección https://...web.app en ambos dispositivos, no localhost.
- Conserva tu correo y contraseña: con ellos recuperarás tu progreso.
- Cada cuenta solo puede leer y cambiar sus propios datos, según firestore.rules.
- Si juegas sin conexión, el progreso queda guardado en ese dispositivo y se sincroniza
  cuando vuelva internet y abras el juego con tu sesión iniciada.
- El plan gratuito tiene límites de uso. Firebase muestra el consumo en la consola.
