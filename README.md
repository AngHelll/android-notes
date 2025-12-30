# Mobile Android

Aplicación móvil Android desarrollada con Gradle.

## Requisitos Previos

- **Android Studio** (última versión recomendada)
- **JDK 8** o superior
- **Android SDK** (instalado automáticamente con Android Studio)

## Configuración Inicial

1. Clona el repositorio:
```bash
git clone <url-del-repositorio>
cd mobile-android
```

2. Abre el proyecto en Android Studio (File → Open → Selecciona la carpeta del proyecto)

3. Android Studio sincronizará automáticamente las dependencias de Gradle

4. Configura el archivo `local.properties` con la ruta de tu Android SDK si es necesario

## Compilar y Ejecutar

**Compilar el proyecto:**
```bash
./gradlew build
```

**Instalar en dispositivo/emulador:**
```bash
./gradlew installDebug
```

**Ejecutar pruebas:**
```bash
./gradlew test
```

## Estructura del Proyecto

```
mobile-android/
├── app/              # Módulo principal de la aplicación
├── gradle/           # Archivos de configuración de Gradle
└── build.gradle      # Configuración del proyecto
```

## Licencia

Este proyecto es privado. Todos los derechos reservados.

