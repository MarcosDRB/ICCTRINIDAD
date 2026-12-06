# ICC La Trinidad — Supabase

Frontend original HTML/CSS/JS; backend Node.js/Express; PostgreSQL en Supabase. Node.js 22 o superior.

## Configuración local (PowerShell)
1. Crear un proyecto en https://supabase.com/dashboard. En Connect, copiar la URI de Session pooler (puerto 5432). Sustituir PASSWORD por la contraseña de base de datos, codificada para URL si contiene caracteres especiales.
2. `Copy-Item .env.example .env`
3. Editar .env con DATABASE_URL, clave administrativa y secreto de sesión. Generar secreto con `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`. Mantener NODE_ENV=development en HTTP local. Si se requiere CA, descargar certificado desde Database Settings e introducirlo en DB_SSL_CA con saltos de línea representados por \n. No desactivar verificación TLS.
4. `npm install` (genera package-lock.json; incluirlo en el repositorio).
5. `npm run start:local` y abrir http://localhost:3000.
6. `npm test -- --runInBand`.

Al iniciar, el backend crea las tablas agenda_events, editable_pages, admin_images con RLS y revocación de acceso anon/authenticated. Importa agenda.json y el contenido main de las páginas editables sin sobrescribir datos existentes. No se requiere SQL manual ni API key. Se espera un proyecto Supabase nuevo o dedicado, usando la conexión del propietario postgres. Desactivar Data API si no se necesita para otros usos.

## Railway y GoDaddy
Subir el proyecto a GitHub privado sin .env ni node_modules. Crear un servicio Railway desde el repositorio. En Variables definir DATABASE_URL, AGENDA_ADMIN_PASSWORD, ADMIN_SESSION_SECRET, NODE_ENV=production y DB_SSL_CA si es necesario. Railway asigna PORT. Generar dominio público, probar y luego agregar dominio personalizado; copiar los registros DNS exactos de Railway en GoDaddy. Mantener HTTPS para las cookies administrativas. No subir secretos al repositorio.

## Administración y límites
El acceso Administrar sigue en Eventos, Prédicas, Liderazgo, Grupos y Testimonios. Las imágenes nuevas se guardan en PostgreSQL como BYTEA, no en Storage; límite original 5 MB por imagen. Para muchas imágenes conviene migrar a Storage. No se migraron datos de una instancia MySQL externa: si existen ediciones previas fuera del ZIP, exportarlas antes de migrar. Antes de abrir al público, probar login, edición, imágenes, persistencia tras reinicio y revisar protección contra intentos de login y HTML administrativo. Configurar copias de seguridad.

## Validación
Se revisó sintaxis JavaScript. No se pudo instalar dependencias en el entorno de preparación por falta de acceso al registro npm; no se ejecutaron Jest ni una conexión Supabase real. El lockfile MySQL antiguo se retiró para regenerarlo con npm install.
