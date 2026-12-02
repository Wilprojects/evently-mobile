
# Evently Mobile

Proyecto final del curso Desarrollo Móvil Nativo para Android.

## Objetivo

Desarrollar una aplicación Android nativa que permita
descubrir eventos, consultar sus detalles, registrarse,
iniciar sesión y suscribirse a eventos.

## Tecnologías

- Kotlin
- Jetpack Compose
- Material 3
- Android Studio
- Gradle Kotlin DSL
- Git y GitHub

## Etapas del proyecto

- V1: Evently Básico + extras (fases 0–15)
- V2: Evently Avanzado (fases 16–23)

## Estado del proyecto

Fase 0: en desarrollo.

## Estructura

- `android/`: aplicación Android nativa.
- `docs/`: documentación y plan maestro.
- `backend-evently/`: se incorporará en la Fase 3.
- `infra-evently/`: se incorporará en la Fase 3.

## Requisitos para ejecutar Android

- Android Studio
- Android SDK compatible
- Emulador Android o dispositivo físico
- JDK compatible con Gradle

## Ejecución

1. Abrir la carpeta `android/` en Android Studio.
2. Sincronizar Gradle.
3. Seleccionar un emulador.
4. Ejecutar el módulo `app`.

Para compilar desde PowerShell:

```powershell
cd android
.\gradlew.bat :app:assembleDebug
```

## Backend

Pendiente de configuración y despliegue en la Fase 3.

## Plan maestro

Ver `docs/Evently_Plan_Maestro_v1.1.md`.

## Estado de requisitos

La implementación de los requisitos EB, EA, C, S y Q
se realizará siguiendo las fases del plan maestro.
