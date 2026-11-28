# Mis Gastos

Aplicación móvil para llevar el control de gastos personales, hecha con **Flutter** y **Firebase**. Proyecto final de Programacion de dispositivos moviles.

**Autora:** Sofía Cortés  
**Maestro:** Alejandro Soto

## ¿Qué hace?

- Registro e inicio de sesión con correo y contraseña (**Firebase Authentication**).
- Agregar gastos con concepto, categoría, monto y fecha.
- Lista de gastos con el **total gastado**.
- Cada usuario solo ve sus propios gastos, guardados en **Cloud Firestore**.
- Cerrar sesión.

## Tecnologías

- Flutter / Dart
- Firebase Authentication (correo y contraseña)
- Cloud Firestore
- Android Studio

## Cómo correr el proyecto

### Requisitos

- Flutter SDK instalado (`flutter --version`).
- Android Studio con un emulador Android (por ejemplo, un Pixel con Android 6.0 / API 23 o superior).
- Conexión a internet, porque la app se conecta a Firebase.

### Pasos

1. Descargar el proyecto:
   ```
   git clone (https://github.com/SofiaCortesss/finalproj-misgastos)
   ```
2. Instalar las dependencias:
   ```
   flutter pub get
   ```
3. Abrir el emulador, o conectar un celular Android con depuración USB.
4. Ejecutar:
   ```
   flutter run
   ```
   O abrir el proyecto en Android Studio, elegir el dispositivo y dar ▶️.

> La primera compilación puede tardar varios minutos. Es normal.

### Configuración de Firebase

No hace falta configurar nada. El proyecto ya incluye los archivos de conexión a Firebase:

- `lib/firebase_options.dart`
- `android/app/google-services.json`

## Cómo probar la app

1. Abrir la app y tocar **"¿No tienes cuenta? Regístrate"**.
2. Crear un usuario nuevo con un correo y una contraseña de al menos 6 caracteres.
3. Tocar **"Agregar gasto"** y llenar los datos.
4. El gasto aparece en la lista y se suma al total.


## Estructura de datos en Firestore

```
usuarios / {uid del usuario} / gastos / {id del gasto}
```

Las reglas de seguridad permiten que cada usuario lea y escriba solo dentro de su propio documento.

## Estructura del proyecto

```
lib/
  main.dart               # Punto de entrada, inicializa Firebase
  firebase_options.dart   # Configuración generada por FlutterFire
pubspec.yaml              # Dependencias
android/                  # Proyecto Android
ios/                      # Proyecto iOS
```
