# Reglas del repositorio

Aplicación de una sola página del sistema de control de acceso, hecha con React 19 y Vite. Consume la API REST de `spring`; la versión en Flask del mismo sistema está en `porteria-2`.

## Comandos

- Instalar: `npm ci` (Node 22 en el CI).
- Probar todo: `npm run lint && npm run build` (obligatorio antes de cada commit). El CI corre además `npm audit --omit=dev --audit-level=high`.
- Correr en local: `npm run dev` (http://localhost:5173). Necesita la API de `spring` en `localhost:31026`; Vite reenvía `/api` hacia ella.
- Entregar: `node ~/repos/herramientas/skills/git/entregar.js "tipo: descripción" --probar "npm run lint && npm run build"`.

## Reglas

- Todo en español: commits, PR, issues y textos de la interfaz.
- Una funcionalidad por rama y por PR, con su issue; commits `tipo: descripción`.
- Nada de force, reset --hard, amend ni rebase sobre lo publicado; se corrige con `git revert`.
- Sin atribución a herramientas de IA en commits, PRs ni archivos. `CLAUDE.md` y `.claude/` nunca se suben.
- Archivos de código de máximo 700 líneas y casi sin comentarios.
- Todo lo nuevo entra con sus pruebas; una tarea solo se cierra con las pruebas en verde y su salida pegada en el PR.
- El `.env` real no se sube; cada variable nueva va documentada en `.env.example`.
- Dependencias nuevas o actualizadas solo con aprobación; `npm audit` no puede dejar hallazgos altos.
- Los datos personales que muestra la app (documento, correo, fotos, ingresos) se tratan según la Ley 1581 de 2012: solo lo que la pantalla necesita.

## Reglas del frontend

- Toda llamada HTTP pasa por `src/services/api.js`; las páginas no usan `fetch` directo.
- El menú y las rutas se muestran según los permisos que envía la API, pero quien decide es la API: nada de reglas de negocio solo en el cliente.
- Un 401 vuelve al login; con contraseña temporal solo queda la pantalla de cambiarla; con el correo sin verificar se va a `/verificar`.
- Móvil primero: el menú lateral pasa a cajón y las tablas a tarjetas. Tema claro y oscuro con contraste AA.
- Modales con foco atrapado, cierre con Escape y el resto de la página inerte. Cada campo con etiqueta asociada y límite de caracteres.
- Colores, tipografía y espaciado salen de las variables de `src/assets/css/compartido/variables.css`; nada de valores sueltos.
- El desafío anti-bot es propio (SHA-256 en el navegador); no se agregan servicios de terceros para eso.
- Un cambio de comportamiento que exista también en `porteria-2` y `spring` se avisa para mantener los tres iguales.

## Estructura

- `src/main.jsx`: monta la app en `#root`.
- `src/App.jsx`: rutas públicas y protegidas.
- `src/services/api.js`: cliente HTTP hacia Spring Boot, sesión y un servicio por área (perfil, portería, pases, fichas, asistencia, mensajes...).
- `src/context/`: sesión (`AuthContext`), confirmaciones, notificaciones y tema.
- `src/hooks/`: `useFetch`, `useDebounce`, `useCaptcha`, `useFotoProtegida` y `useTilt`.
- `src/components/ui/`: piezas reutilizables (modal, toast, skeleton, campo, captcha, gráfica, foto de usuario).
- `src/components/layout/`: `MainLayout`, `AuthLayout`, `Navbar`, `Sidebar` y `RutaProtegida`.
- `src/components/`: carnet digital, conversación, importación de Excel, equipos, formulario de usuario y recorrido guiado.
- `src/pages/`: una página por pantalla.
- `src/index.css`: importa las hojas de estilo en el orden en que se cargan.
- `src/assets/css/`: estilos `compartido/`, `layout/` y `vistas/` por pantalla; `src/assets/img/` con el logo.
- `public/`: favicon.
- `vite.config.js`: puerto 5173 y proxy de `/api` a `localhost:31026`.
- `.oxlintrc.json`: reglas de oxlint (hooks de React).
