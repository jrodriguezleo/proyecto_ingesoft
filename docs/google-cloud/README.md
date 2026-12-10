# Evidencia de Configuración en Google Cloud (`[T01]` · `SCRUM-7`)

Proyecto configurado en Google Cloud Console: **`unal-space-dev`** (`unal-space-dev-516416`)  
Cliente OAuth 2.0 (Web application): **`unal-space-web-dev`**

> **Nota de seguridad:** Ninguna de las capturas expone el `Client Secret` completo ni credenciales sensibles. El secreto se entrega únicamente por canal privado al equipo para configurarlo en el archivo local `.env` (ignorado en `.gitignore`).

## Capturas de verificación

1. **Google Calendar API habilitada (`API Enabled`)**  
   ![Google Calendar API habilitada](01-google-calendar-api-habilitada.png)

2. **Pantalla de consentimiento OAuth — Público y usuarios de prueba (modo *Testing*)**  
   Incluye los 4 integrantes del equipo (`@unal.edu.co`) y `unalspace@gmail.com`.  
   ![Usuarios de prueba OAuth](02-oauth-audience-usuarios-prueba.png)

3. **Acceso a datos — Scope mínimo configurado (`calendar.app.created`)**  
   ![Scopes de acceso a datos](03-oauth-data-access-scopes.png)

4. **Cliente OAuth `unal-space-web-dev` — Orígenes y Redirect URI (`:3001`) con secreto oculto (`****42Ty`)**  
   ![Cliente OAuth unal-space-web-dev](04-oauth-client-unal-space-web-dev.jpg)

## Cómo usarlo en tu máquina

1. Pide el client secret por interno. Nunca lo pegues en Jira, en el repo ni en capturas.
2. En `backend/.env` pon `GOOGLE_CLIENT_ID` y `GOOGLE_CLIENT_SECRET`.
3. Para conectar Google Calendar tienes que entrar con una de las cuentas registradas como usuario de prueba.

Si Google responde `redirect_uri_mismatch`, revisa que `GOOGLE_REDIRECT_URI` en tu `.env` sea exactamente `http://localhost:3001/api/google-calendar/oauth/callback`.
