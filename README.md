# LimpiaT

Aplicación móvil en Flutter para el servicio de limpias de Tulancingo de Bravo, Hidalgo: muestra las rutas del camión recolector y avisa a los vecinos cuando está por pasar. Proyecto integrador académico (UTEC Tulancingo, 2021), sin mantenimiento.

## Problema que atiende

El planteamiento del proyecto, tal como aparece en la pantalla "Acerca de": el sistema de limpias deficiente hace que en muchas colonias haya basura en las esquinas a cualquier hora. Los objetivos eran reducir la contaminación en la región y mantener las calles más limpias.

## Funciones

- Registro, inicio de sesión y recuperación de contraseña con Firebase Authentication.
- Tabla de rutas por colonia: calles, número de camión y notas, con alta y baja de rutas.
- Formulario para enviar reportes y comentarios.
- Suscripción a notificaciones push con el aviso de que el camión está por pasar por el domicilio.
- Pantalla de sensor que escribe en Firebase Realtime Database.
- Pantallas "Acerca de" y "Desarrolladores".

El código está en `flutter_application_1/`; las pantallas, en `lib/pages/`.

## Ejecutar

```bash
cd flutter_application_1
flutter pub get
flutter run
```

El proyecto se escribió con Dart `>=2.12 <3.0` y los paquetes de Firebase de 2021 (`firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_database`, `firebase_messaging`). Con un Flutter actual hay que actualizar esas dependencias antes de compilar.

## Firebase

La base de datos del proyecto de Firebase original ya no responde. Para que la aplicación funcione necesitas un proyecto propio con Authentication (correo y contraseña), Cloud Firestore, Realtime Database y Cloud Messaging, y después:

1. Sustituye `android/app/google-services.json` por el de tu proyecto.
2. Cambia la clave de API en las URL de `lib/pages/logIn.dart`, `registopage.dart` y `forgotupassword.dart`.
3. Cambia la URL de la base de datos en `lib/pages/sensor.dart`.
