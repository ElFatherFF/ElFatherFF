# EL FATHER FF — prototipo Android 0.2.0

Proyecto Android nativo para Samsung Galaxy Z Fold 5.

## Funciones de esta versión
- Interfaz oscura roja/negra con secciones Inicio, Gaming, Replay, Protección y Actualizaciones.
- Estado básico de batería y temperatura de batería.
- Acceso para abrir Free Fire cuando está instalado con el paquete habitual.
- Servicio de primer prototipo para botón flotante “F”, movible, y panel informativo.
- Solicitud explícita del permiso Android “Mostrar sobre otras apps”.

## Limitaciones reales
El HUD muestra información de estado y texto informativo, no datos falsos: FPS y ping de Free Fire no están disponibles para una app normal externa. La grabación de pantalla aún no está implementada; requerirá MediaProjection, confirmación del sistema y un servicio de primer plano específico. El panel no automatiza toques, no altera el juego ni garantiza evitar sanciones.

## Compilar
Abre el proyecto en Android Studio (JDK 17, Android SDK 35) o usa el workflow de GitHub Actions incluido para generar un APK de depuración. El APK no está incluido en este ZIP.
