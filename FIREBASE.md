# Activar las cuentas de usuario (Firebase, gratis)

Unos 10 minutos. Todo se hace en el navegador con tu cuenta de Google. El plan gratuito (Spark) no pide tarjeta.

## 1. Crear el proyecto
1. Entra en https://console.firebase.google.com y pulsa **Crear un proyecto**.
2. Nombre: `padel-protect`. Si pregunta por Google Analytics o Gemini, desactívalos. Pulsa **Crear proyecto**.

## 2. Registrar la app web
1. En la página del proyecto, pulsa el icono **</>** (Web).
2. Apodo: `Padel Protect`. No marques "Firebase Hosting". Pulsa **Registrar app**.
3. Aparece un bloque `const firebaseConfig = { apiKey: ..., authDomain: ..., projectId: ..., ... }`. **Cópialo entero y pásaselo a Claude.** No es secreto: la seguridad está en las reglas del paso 5.

## 3. Activar el inicio de sesión con Google
1. Menú izquierdo: **Compilación → Authentication → Comenzar**.
2. Pestaña **Método de inicio de sesión** → **Google** → **Habilitar**, elige tu correo de asistencia y **Guardar**.
3. Pestaña **Configuración → Dominios autorizados → Agregar dominio**: escribe `nachoprepa.github.io` y guarda.

## 4. Crear la base de datos
1. Menú izquierdo: **Compilación → Firestore Database → Crear base de datos**.
2. Ubicación: una de Europa (por ejemplo `eur3` o `europe-southwest1`, Madrid). Modo: **producción**. Pulsa **Crear**.

## 5. Pegar las reglas de seguridad
1. En Firestore, pestaña **Reglas**.
2. Borra lo que haya, pega todo el contenido de [firestore.rules](firestore.rules) y pulsa **Publicar**.

## 6. Primer acceso
Cuando Claude ponga tu configuración en la app, abre https://nachoprepa.github.io/mi-entreno/, pulsa **Entrar con Google** y entra **tú primero**: la primera cuenta que entra queda como administrador, y tus ejercicios y rutinas se suben a la nube.

Sin entrar con un correo autorizado, la app solo muestra la pantalla de acceso.

Después, en **Ajustes → Usuarios**, añade el correo de cada persona, sea de Google o no:
- **Lector**: ve las rutinas que le compartas y apunta sus entrenos.
- **Editor**: además puede crear y editar ejercicios y rutinas.

Para compartir una rutina con un lector: edita la rutina y marca su correo en **Compartir con**.

## 7. Activar «Cómo llega hoy» (opcional)
Necesita las reglas del paso 5 en su última versión. En **Ajustes → Cómo llega hoy**, escribe tu nombre y un contacto y pulsa **Activar**. La app pide permiso a cada deportista antes de preguntarle nada; quien dice que no entrena igual.

## 8. Entrar con correo y contraseña (opcional)
Haz los pasos **en este orden**. Con las reglas antiguas, alguien podría registrarse con el correo de otra persona y ver sus datos.
1. Publica la última versión de [firestore.rules](firestore.rules), como en el paso 5.
2. Cierra la app, vuelve a abrirla y entra en **Ajustes**. Si sale el aviso «Falta publicar las reglas nuevas», no sigas: repite el paso anterior.
3. En **Authentication → Método de inicio de sesión → Agregar proveedor nuevo → Correo electrónico/contraseña**, activa solo la primera opción (no «Vínculo del correo electrónico») y pulsa **Guardar**.

La primera vez, cada persona pulsa **Crear mi contraseña** y la elige desde un enlace que le llega al correo. Si la olvida, hace lo mismo. Con Google se sigue entrando igual. Los datos van unidos al correo, así que cambiar de forma de entrar no borra nada.

## 9. Enviar los enlaces desde un Gmail
Los correos de Firebase (`noreply@padel-protect.firebaseapp.com`) pueden no llegar a Yahoo. En **Authentication → Plantillas → Configuración del SMTP** se envían desde un Gmail: servidor `smtp.gmail.com`, puerto `465`, modo `SSL`, y como contraseña una [contraseña de aplicación](https://myaccount.google.com/apppasswords), que necesita la verificación en dos pasos. Si cambias la contraseña de ese Gmail, Google la anula y hay que crear otra y pegarla aquí. El nombre del remitente se cambia en la plantilla **Restablecer contraseña**.
