# Activar la sincronización con Google Drive

La app guarda una copia de tus datos en una carpeta privada de tu Google Drive, a la que solo tiene acceso la app. Así el Mac y el móvil comparten los mismos ejercicios, rutinas y entrenos. Es gratis.

1. Entra en https://console.cloud.google.com con tu cuenta de Google y acepta las condiciones si te las pide.
2. Arriba a la izquierda, en el selector de proyectos, pulsa **Nuevo proyecto**. Ponle de nombre `Mi entreno` y pulsa **Crear**. Comprueba que queda seleccionado.
3. Abre https://console.cloud.google.com/apis/library/drive.googleapis.com y pulsa **Habilitar** (Enable).
4. Abre https://console.cloud.google.com/auth/overview y pulsa **Empezar** (Get started):
   - Nombre de la app: `Mi entreno`. Correo de asistencia: el tuyo.
   - Público (Audience): **Externo** (External).
   - Correo de contacto: el tuyo. Acepta la política y pulsa **Crear**.
5. Abre https://console.cloud.google.com/auth/audience. En **Usuarios de prueba** (Test users), pulsa **Añadir usuarios** y escribe tu correo de Gmail. Guarda.
6. Abre https://console.cloud.google.com/auth/clients y pulsa **Crear cliente**:
   - Tipo de aplicación: **Aplicación web**.
   - Nombre: `Mi entreno web`.
   - En **Orígenes de JavaScript autorizados**, pulsa **Añadir URI** y escribe exactamente `https://nachoprepa.github.io`
   - Pulsa **Crear**.
7. Copia el **ID de cliente** (termina en `.apps.googleusercontent.com`) y pásaselo a Claude. No hace falta el "secreto de cliente".

Al conectar por primera vez, Google te avisará de que la app no está verificada. Es normal porque la app es tuya: pulsa **Continuar**.
