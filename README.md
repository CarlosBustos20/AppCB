# AppCB

Aplicación móvil Android desarrollada en **Java** con **Android Studio** para la gestión de pedidos, consulta de historial en la nube, persistencia local sin conexión e interacción con funciones nativas del dispositivo (GPS, mapas y sensor de proximidad).

## Tecnologías y arquitectura
- **Lenguaje e interfaz:** Java y XML en Android Studio.
- **Autenticación y base de datos en la nube:** Firebase Authentication y Cloud Firestore (asociando registros al `uid` del usuario, con edición y eliminación con confirmación).
- **Base de datos local:** SQLite con operaciones CRUD y persistencia incluso sin conexión a red.
- **Ubicación, mapas y sensores:** Location / GPS API, *Intents* para mapas y sensor de proximidad del dispositivo (verificado en dispositivo físico).

## Intents implementados
### Intents explícitos
- Navegación interna entre pantallas de la aplicación (`Login`, `Registro`, `MiPedido`, `PedidoConfi`, `Historial`, `Ayuda`).

### Intents implícitos
- Apertura de mapa con coordenadas (`Intent.ACTION_VIEW` con URI `geo:lat,lng`).
- Apertura de enlace web / menú (`Intent.ACTION_VIEW`).
- Marcador telefónico (`Intent.ACTION_DIAL` con URI `tel:...`).
- Envío de correo electrónico (`Intent.ACTION_SENDTO` con URI `mailto:...`).

## Requisitos de ejecución
- Android Studio con soporte para proyectos Android en Java y Gradle.
- Dispositivo Android físico (recomendado para probar GPS real y sensor de proximidad) o emulador con servicios de Google Play.
- Conexión a Internet para Firebase Authentication, Cloud Firestore y mapas (SQLite funciona sin conexión).
- Permisos de ubicación (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`) y demás permisos configurados en `AndroidManifest.xml`.

## Resumen de pruebas (5 casos de prueba)
1. **Autenticación (Firebase Auth):** Registro o inicio de sesión válido y validación de acceso con `uid`.
2. **Creación y confirmación de pedidos:** Flujo entre `MiPedido` y `PedidoConfi` verificando el traspaso de datos.
3. **Historial en Cloud Firestore:** Listado filtrado por `uid`, edición de cantidad y eliminación con confirmación.
4. **Persistencia local en SQLite:** Operaciones CRUD y comprobación de persistencia tras cerrar y reabrir la app (incluso sin conexión).
5. **GPS, mapa y sensor de proximidad:** En `Ayuda`, obtención de coordenadas GPS, apertura en el mapa y respuesta del sensor de proximidad ante cambios de distancia.

## Entrega del APK
El archivo compilado (`app-debug.apk`, generado mediante **Build -> Build Bundle(s) / APK(s) -> Build APK(s)** en Android Studio) se entrega por separado por el canal indicado, ya que la subida web de GitHub limita los archivos individuales a un máximo de 25 MB.
