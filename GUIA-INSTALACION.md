# Cancha Norte Pádel: puesta en marcha

La base de datos ya está creada en tu Supabase, en el proyecto **App Padel**, con las reglas de seguridad puestas:

- Todos pueden **ver** los torneos (sin cuenta).
- Solo la cuenta del club puede **crear, editar o borrar**.

`config.js` ya tiene la conexión cargada. Te faltan tres cosas.

---

## Paso 1. Crear la cuenta del club (usuario y contraseña)

1. Entrá a https://supabase.com/dashboard y abrí el proyecto **App Padel**.
2. Menú izquierdo: **Authentication** > **Users** > **Add user** > **Create new user**.
3. Completá:
   - **Email:** `club@canchanorte.app`
   - **Password:** la que quieras (larga, y que no uses en otro lado).
   - Marcá **Auto Confirm User**.
4. En la app, la persona del club entra con **Usuario: `club`** y esa contraseña. (Por dentro la app agrega `@canchanorte.app` al usuario.)

Si querés otro usuario, por ejemplo `administracion`, creá el correo `administracion@canchanorte.app` y avisame: hay que cambiar ese correo también en las reglas de la base de datos. Si no, el sistema no te va a dejar guardar.

## Paso 2. Que nadie más pueda crear cuentas

En **Authentication** > **Sign In / Providers** (o **Settings**), desactivá **Allow new users to sign up**. Aunque alguien lograra crear una cuenta, las reglas igual le impiden modificar torneos, pero así queda doble seguro.

## Paso 3. Publicar la página (gratis)

Opción más simple, sin instalar nada: **Cloudflare Pages**.

1. Creá una cuenta gratis en https://dash.cloudflare.com.
2. **Workers & Pages** > **Create** > **Pages** > **Upload assets** (subir archivos directamente).
3. Ponele un nombre al proyecto y subí **todo el contenido de esta carpeta** (`index.html`, `config.js`, `sw.js`, `manifest.webmanifest` y la carpeta `icons`). No hace falta subir esta guía.
4. Te da una dirección tipo `cancha-norte.pages.dev`. Esa es la dirección que van a usar todos.

Alternativas gratis equivalentes: Netlify (arrastrar la carpeta en app.netlify.com/drop) o GitHub Pages.

No hace falta autorizar la dirección en Supabase: el login con usuario y contraseña funciona desde cualquier dirección.

## Paso 4. Probar

1. Abrí la dirección en el celular. Tiene que decir "Todavía no hay torneos".
2. Tocá **Acceso club**, entrá con `club` y tu contraseña, y creá un torneo de prueba.
3. Abrí la misma dirección en otro celular (sin entrar): tiene que ver el torneo y no tener ningún botón para editar.

## Instalar la app en el celular

- **iPhone / iPad:** abrir la dirección en **Safari** > botón **Compartir** > **Agregar a inicio**.
- **Android:** abrir la dirección en **Chrome** > menú **⋮** > **Instalar app** (o **Agregar a la pantalla principal**).

La app también se ve directo en el navegador, sin instalar nada.

---

## Importante: el plan gratuito de Supabase pausa los proyectos

Un proyecto del plan gratuito se **pausa** si pasa aproximadamente una semana sin actividad (por ejemplo, si un tiempo no se hacen torneos ni nadie abre la app). Mientras está pausado la app no carga datos nuevos. Para reactivarlo: dashboard de Supabase > proyecto App Padel > **Resume project** (los datos no se pierden). Con el plan **Pro** (de pago) no se pausa nunca.

## Cambios futuros

Cada vez que se actualice la app, se vuelven a subir los archivos a Cloudflare Pages (mismo paso 3). Los torneos no se pierden porque viven en Supabase, no en la página.

## Si algo falla

- **"Sin conexión con el servidor" apenas abre:** puede ser que el proyecto esté pausado (ver arriba) o que no haya internet.
- **"Usuario o contraseña incorrectos":** el usuario se escribe sin `@`, solo `club`. Revisá la contraseña en Authentication > Users, y que el usuario esté confirmado.
- **Entra pero no guarda ("No se pudo guardar"):** el correo del usuario tiene que ser exactamente `club@canchanorte.app`.
