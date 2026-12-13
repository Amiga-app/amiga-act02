# Conectar AMIGA a Firebase (unos 20 minutos, plan gratuito)

Con Firebase, cualquier persona usa AMIGA desde su celular, sin cuenta de Claude, y el equipo ve en vivo en el panel sus alertas, citas y ánimo. La app ya trae el código; solo falta crear la base de datos y pegar los datos de conexión.

Necesitas una cuenta de Google y el repositorio ya publicado en GitHub Pages (ver COMO_PUBLICAR.md).

## 1. Crear el proyecto
1. Entra a https://console.firebase.google.com con tu cuenta de Google.
2. «Crear un proyecto» → nombre `amiga-app` → puedes desactivar Google Analytics → «Crear proyecto».

## 2. Activar el inicio de sesión
1. Menú izquierdo: **Compilación → Authentication → Comenzar**.
2. En «Método de acceso» habilita **Anónimo** (los clientes entran sin dar datos a Firebase) y **Correo electrónico/contraseña** (para el equipo).
3. Pestaña **Usuarios → Agregar usuario**: escribe el correo y una contraseña segura del equipo. Esa cuenta entrará al panel.
4. Copia el **UID** de ese usuario (columna «UID de usuario»). Lo usarás en el paso 5.
5. Pestaña **Configuración → Dominios autorizados → Agregar dominio**: escribe `TU-USUARIO.github.io`.

## 3. Registrar la app web y copiar la configuración
1. En «Descripción general del proyecto», toca el ícono **</>** (Web).
2. Apodo: `AMIGA` → «Registrar app». No necesitas Firebase Hosting.
3. Firebase muestra un bloque `const firebaseConfig = { apiKey: ..., authDomain: ..., ... }`. Copia esos seis valores.
4. En GitHub, abre `firebase-config.js`, toca el lápiz y reemplaza cada `PEGA_AQUI...` por el valor correspondiente. «Commit changes».

Estos valores no son secretos: identifican tu proyecto. Lo que protege los datos son las reglas del paso 5.

## 4. Crear la base de datos
1. **Compilación → Firestore Database → Crear base de datos**.
2. Ubicación: `southamerica-east1 (São Paulo)` o la que aparezca por defecto.
3. Elige **modo de producción** → «Crear».

## 5. Pegar las reglas de seguridad
1. En Firestore, pestaña **Reglas**.
2. Borra lo que hay y pega el contenido del archivo `firestore.rules` de este repositorio.
3. Cambia `UID_DEL_EQUIPO` por el UID que copiaste en el paso 2 → «Publicar».

Con estas reglas cada cliente solo puede leer y escribir sus propios datos, y solo la cuenta del equipo ve a todos los clientes y confirma citas.

## 6. Probar
1. En un celular, abre `https://TU-USUARIO.github.io/amiga-act02/`, crea una cuenta, registra tu ánimo y agenda una cita.
2. En el computador (o en una ventana de incógnito), abre `https://TU-USUARIO.github.io/amiga-act02/#admin` y entra con el correo del equipo. Debe decir **«En vivo · Firebase»** y mostrar la cita.
3. Toca «Confirmar»: al celular le llega el aviso «Tu cita está confirmada».

Si la app sigue diciendo «modo demostración», ciérrala y ábrela dos veces: la primera vez descarga la configuración nueva.

## Importante antes de usarla con personas reales
- Es un prototipo académico: usen datos de prueba. Para atender usuarios reales hace falta una política de datos revisada por un abogado, el registro de la base de datos ante la SIC si aplica, y psicólogos reales detrás del panel.
- El plan gratuito (Spark) de Firebase alcanza de sobra para una demostración.
- No abras el panel en la misma ventana del navegador donde usas la app como cliente: al entrar como equipo, esa ventana deja de ser el cliente.
