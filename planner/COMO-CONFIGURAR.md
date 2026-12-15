# Mi planner diario: cómo conectarlo con Google

La página vive en `https://sanznatali26-hub.github.io/habitos/planner/`.
Tus tareas, rutina y notas se guardan en tu propio Google Drive, en una carpeta oculta que solo usa esta app. La agenda se lee de tu Google Calendar, sin modificarlo.

Para eso Google pide crear, una sola vez, un «ID de cliente». Son unos 15 minutos.

## 1. Crear el proyecto
1. Entra a https://console.cloud.google.com con la cuenta de Google cuyo calendario quieres ver.
2. Arriba, en el selector de proyectos, elige **Nuevo proyecto**. Nombre: `Mi planner`. Crear.
3. Verifica que arriba quede seleccionado **Mi planner**.

## 2. Activar Calendar y Drive
1. Menú ☰ → **APIs y servicios** → **Biblioteca**.
2. Busca **Google Calendar API** → **Habilitar**.
3. Vuelve a la Biblioteca, busca **Google Drive API** → **Habilitar**.

## 3. Pantalla de consentimiento
1. Menú ☰ → **APIs y servicios** → **Pantalla de consentimiento de OAuth** (puede llamarse **Google Auth Platform**). Toca **Comenzar**.
2. Nombre de la app: `Mi planner`. Correo de asistencia: el tuyo.
3. Público:
   - Si usas una **cuenta de trabajo** (Google Workspace) y te deja elegir **Interno**, elige **Interno**: no hace falta nada más.
   - Si no, elige **Externo**. Después, en **Público** → **Usuarios de prueba**, agrega tu propio correo. Deja la app en modo «Prueba».
4. Datos de contacto: tu correo. Acepta y **Crear**.

## 4. Crear el ID de cliente
1. **Clientes** (o **Credenciales** → **Crear credenciales** → **ID de cliente de OAuth**).
2. Tipo de aplicación: **Aplicación web**. Nombre: `Planner web`.
3. En **Orígenes autorizados de JavaScript** agrega exactamente:
   `https://sanznatali26-hub.github.io`
   (sin barra al final). No hace falta completar «URI de redireccionamiento».
4. **Crear**. Copia el **ID de cliente** (termina en `.apps.googleusercontent.com`).

## 5. Pegarlo en el planner
Abre `https://sanznatali26-hub.github.io/habitos/planner/`, pega el ID en el recuadro amarillo y toca **Guardar**. Luego toca **Entrar con Google** y acepta los dos permisos (ver tu calendario y guardar datos de la app en Drive).

Si quieres que quede fijo para todos tus dispositivos, pásale el ID a Claude para que lo deje escrito en `planner/config.js`. El ID de cliente no es secreto: solo funciona desde tu página.

## Problemas comunes
- **«Acceso bloqueado: la app no completó la verificación»**: falta agregarte en **Usuarios de prueba** (paso 3).
- **«Esta app está bloqueada» o error 403 con la cuenta de trabajo**: tu empresa no permite apps propias. Hay que pedir a quien administra Google en la empresa que la habilite, o usar el planner sin agenda.
- **Se abre una ventana y se cierra**: permite ventanas emergentes para `sanznatali26-hub.github.io`.
- **`origin_mismatch`**: revisa que el origen del paso 4 sea exactamente `https://sanznatali26-hub.github.io`.

## Pasar tus datos desde la versión de Claude
En el planner de Claude, abajo, toca **Copiar mis datos**. En esta página, en **Tus datos**, toca **Importar datos**, pega y confirma.
