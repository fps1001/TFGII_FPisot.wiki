
# Manual del Programador

## Introducción
Este manual proporciona una guía técnica detallada para desarrolladores interesados en colaborar en el proyecto **Eco City Tours**. Incluye la configuración del entorno, la estructura del proyecto, servicios externos, pasos para compilar y ejecutar la aplicación, y pruebas del sistema.

---

## Estructura del Proyecto

El proyecto sigue buenas prácticas en la organización de directorios:

- **`/`**: Contiene el archivo de licencia, `.gitignore` y el `README.md` con información general del proyecto.
- **`/project-docs/`**: Documentación del proyecto en formato LaTeX.
- **`/project-prototype/`**: Prototipos de uso de Modelos LLM con ejemplos de prompting y RAG (cuaderno Python y LangFlow).
- **`/project-app/`**: Proyecto Flutter desarrollado de manera incremental desde una plantilla básica.

---

## Configuración del Entorno

Para trabajar en el desarrollo de **Eco City Tours**, se recomienda usar las siguientes herramientas:

### Herramientas necesarias
1. **Visual Studio Code**: Editor de código con extensiones útiles para Flutter y Dart.
2. **Android Studio**: Configuración de emuladores Android.
3. **Flutter SDK**: Framework para el desarrollo multiplataforma.
4. **GitHub Copilot**: Extensión opcional para sugerencias de código basadas en IA.

### Pasos para configurar el entorno
1. Descarga e instala [Visual Studio Code](https://code.visualstudio.com/).
2. Instala las extensiones necesarias:
   - Abre la pestaña de extensiones en VS Code (`Ctrl+Shift+X`).
   - Busca e instala las extensiones **Flutter** y **Dart**.
3. Descarga e instala [Android Studio](https://developer.android.com/studio).
   - Configura emuladores Android en el `AVD Manager`.
4. Descarga el [Flutter SDK](https://flutter.dev/docs/get-started/install).
   - Agrega el binario de Flutter al `PATH` del sistema:
     ```bash
     export PATH="$PATH:/ruta/del/flutter/bin"
     ```
   - Verifica la instalación:
     ```bash
     flutter doctor
     ```
5. Instala [GitHub Copilot](https://github.com/features/copilot).
   - Inicia sesión con tu cuenta de GitHub.

### Extensiones adicionales recomendadas
- **Error Lens**: Muestra errores directamente en el editor.
- **Pubspec Assist**: Facilita la edición de `pubspec.yaml`.
- **Bloc**: Herramienta para aplicaciones basadas en el patrón Bloc.
- **Awesome Flutter Snippets**: Snippets predefinidos para widgets y estructuras comunes.

---

## Obtención del Código Fuente

El código fuente está disponible en GitHub. Sigue estos pasos para obtenerlo:

1. Asegúrate de tener [Git](https://git-scm.com/) instalado.

*(Aquí debes añadir manualmente el paso para clonar el repositorio)*.

3. Cambia al directorio de la aplicación:
   ```bash
   cd TFGII_FPisot/project-app/project_app
   ```

---

## Configuración de Servicios Externos

### Google Cloud Platform
La aplicación utiliza los siguientes servicios:
- **Google Maps SDK for Android**: Para mostrar mapas.
- **Google Places API**: Para obtener información sobre puntos de interés.
- **Google Directions API**: Para calcular rutas.
- **Generative AI (Gemini)**: Funcionalidades avanzadas de LLM.

#### Pasos para configurar Google Cloud:
1. Regístrate en [Google Cloud Platform](https://cloud.google.com/) y crea un nuevo proyecto.
2. Activa las siguientes APIs:
   - Maps SDK for Android
   - Places API
   - Directions API
   - Generative AI API (Gemini)
3. Genera claves API y configúralas en el archivo `.env`:
   ```plaintext
   GOOGLE_API_KEY=<TU_CLAVE>
   GEMINI_API_KEY=<TU_CLAVE>
   GOOGLE_DIRECTIONS_API_KEY=<TU_CLAVE>
   GOOGLE_PLACES_API_KEY=<TU_CLAVE>
   ```

---

### Firebase
Firebase se usa para almacenamiento y análisis de errores:
- **Cloud Firestore**: Base de datos en tiempo real.
- **Crashlytics**: Análisis y reporte de errores.

#### Pasos para configurar Firebase:
1. Regístrate en [Firebase Console](https://firebase.google.com/) y crea un proyecto.
2. Configura **Cloud Firestore**:
   - Habilita Firestore en modo "Producción".
3. Configura **Crashlytics**:
   - Sigue las instrucciones en Firebase Console para integrarlo.
4. Descarga `google-services.json` y colócalo en `/android/app/`.
5. Agrega variables de entorno en `.env`:
   ```plaintext
   FIREBASE_API_KEY=<TU_CLAVE>
   FIREBASE_PROJECT_ID=eco-city-tour
   ```

---

## Compilación y Ejecución del Proyecto

Sigue estos pasos para compilar y ejecutar la aplicación:

1. Asegúrate de que el archivo `.env` esté configurado.
2. Instala las dependencias:
   ```bash
   flutter pub get
   ```
3. Compila y ejecuta la aplicación:
   ```bash
   flutter run
   ```

---

## Pruebas del Sistema

### Control de Calidad del Código
Se utiliza **SonarCloud** para analizar la calidad del código:
1. Automatiza el análisis con el archivo `.github/workflows` en GitHub Actions.
2. Ejecuta pruebas automatizadas y genera un reporte de cobertura:
   ```bash
   flutter test --coverage
   ```

### Pruebas Funcionales
Pruebas manuales iniciales verificaron la precisión y relevancia de los LLM para generar rutas.

### Pruebas Automatizadas
Pruebas desarrolladas con:
- **`test`**: Para pruebas unitarias.
- **`bloc_test`**: Para lógica de negocio.
- **`mocktail`**: Para mocks de servicios.

Ejecuta las pruebas con:
```bash
flutter test --coverage
```

