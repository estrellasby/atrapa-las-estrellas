# Atrapa las estrellas

Un juego web sencillo para atrapar estrellas. Funciona en computadora con WASD o las flechas y en teléfonos con un joystick táctil que aparece al tocar la pantalla.

- Jugar: https://estrellas-efa68.web.app/
- Código: https://github.com/estrellasby/atrapa-las-estrellas

## Descargar APK Android

[Descargar atrapa-las-estrellas.apk](https://raw.githubusercontent.com/estrellasby/atrapa-las-estrellas/main/android/atrapa-las-estrellas.apk)

Necesita Android 7 o posterior. Si el teléfono lo pide al abrirla, permite instalar apps de esa fuente.

## Ejecutarlo en tu computadora

Abre esta carpeta en una terminal y ejecuta:

```bash
python -m http.server 8000
```

Luego visita http://localhost:8000.

## Guardado en la nube

El juego usa Firebase Authentication y Cloud Firestore. Para conectarlo a tu propio proyecto, reemplaza la configuración de `firebase-config.js` con la de tu aplicación web y publica las reglas de `firestore.rules`. No publiques claves privadas ni cuentas de servicio. La configuración web de Firebase incluida aquí está diseñada para estar en el cliente; las reglas de Firestore deben proteger los datos.

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo `LICENSE`.
