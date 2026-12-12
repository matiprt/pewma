# Guía GitHub para Pewma — paso a paso

Esta guía explica cómo poner Pewma en GitHub, publicarla como app
instalable y dejar los respaldos de datos versionados, todo gratis.

## Parte 1 — Crear el repositorio y subir la app (15 min)

### 1.1 Requisitos

- Una cuenta gratuita en https://github.com (verificada con tu email).
- Los archivos de este kit (todo el contenido de `pewma-repo-github/`).

### 1.2 Crear el repo

1. Entrá a https://github.com/new
2. Repository name: `pewma`
3. Visibilidad: **Private** recomendado (podés cambiarlo a Public más
   adelante si querés que se vea; para usar GitHub Pages con el plan
   gratis conviene **Private + Pages habilitado** o Public).
4. NO marques "Add a README", ni .gitignore, ni licencia (ya vienen en
   este kit).
5. **Create repository**.

### 1.3 Subir los archivos (sin instalar nada)

En la página del repo vacío, hacé clic en **uploading an existing file**
(link debajo del título "…or push an existing repository from the command
line"). Después:

1. En tu PC: descomprimí `pewma-repo-github.zip` en una carpeta.
2. Entrá a esa carpeta, seleccioná **TODOS** los archivos y carpetas
   (incluidos los que empiezan con punto: `.gitignore` y `.github`) y
   arrastralos a la página de GitHub. En Windows, activá "Elementos
   ocultos" en el explorador para ver las carpetas con punto.
3. Abajo, en "Commit changes", escribí: `Versión inicial de Pewma`
4. **Commit changes**. Listo, la app ya está en GitHub.

### 1.4 Activar GitHub Pages (publicación automática)

1. En el repo: pestaña **Settings** → sección **Pages** (izquierda).
2. **Build and deployment** → Source: **GitHub Actions**.
3. Andá a la pestaña **Actions**: vas a ver el workflow
   "Deploy Pewma a GitHub Pages" corriendo (≈1 min).
4. Cuando termine (círculo verde ✓), volvé a **Settings → Pages**:
   arriba figura tu URL pública, algo como
   `https://tu-usuario.github.io/pewma/`.

Esa URL es LA app: abrila en el celular e instalala
(menú ⋮ → "Instalar aplicación" en Android Chrome).

**Nota:** el workflow ya viene incluido
(`​.github/workflows/deploy-pages.yml`), no hay que crear nada.
Cada vez que subas una nueva versión de `index.html`, el sitio se
actualiza solo.

## Parte 2 — Respaldos de datos versionados (los "datos en GitHub")

**Idea clave:** la app y sus datos viven separados.

- Repo `pewma` → el código (público o privado, sin datos).
- Repo `pewma-backups` → **privado**, solo respaldos JSON con fecha.

### 2.1 Crear el repo de respaldos

1. https://github.com/new → nombre: `pewma-backups`
2. Visibilidad: **Private** (¡SIEMPRE! acá van datos de clientes).
3. Create repository.
4. Subí un primer archivo: arrastrá tu último `pewma-respaldo-YYYY-MM-DD.json`
   con ese nombre (GitHub no permite carpetas vacías por upload web, con
   archivos ya no es problema).

### 2.2 Rutina de respaldo (2 minutos por mes)

1. En la app: **Mi negocio → Exportar JSON** (o el botón "Respaldar" en
   Ajustes) → se descarga `pewma-respaldo-AAAA-MM-DD.json`.
2. Entrá a `https://github.com/tu-usuario/pewma-backups` → botón
   **Add file → Upload files** → arrastrá el JSON →
   Commit: `Respaldo 2026-12-11` → **Commit changes**.
3. Quedó versionado: cada respaldo es un commit distinto, con fecha,
   historial completo y posibilidad de volver a cualquiera.

**Para restaurar:** descargá el JSON del repo → en la app:
**Mi negocio → Importar JSON** → elegir el archivo. Todo vuelve.

### 2.3 Por qué así y no "todo junto"

- GitHub no es base de datos: la app no puede consultar datos desde un
  repo. Los datos operativos siguen en el navegador; el repo guarda
  versiones para recuperarlos.
- El historial de Git te da auditoría gratis: qué cambió entre respaldo y
  respaldo (¡hasta podés ver la diferencia de saldo entre dos fechas!).
- Separar código de datos evita subir accidentalmente datos de clientes
  a un repo público.

## Parte 3 — Buenas prácticas

- **Nunca subas `.env` ni claves.** Ya está cubierto por `.gitignore`;
  si algún día la app usa servicios externos, las claves van en
  Settings → Secrets and variables → Actions.
- **Activá 2FA** en GitHub (Settings → Password and authentication).
  Protege TODO tu trabajo.
- **Un commit = un cambio con sentido.** "Actualizo precios de
  filamento", "Agrego campo CUIT al cliente". Evitá "cambios varios".
- **Regla de oro del respaldo:** antes de limpiar datos del navegador
  del teléfono, exportar JSON y commitearlo. Sin excepción.

## Parte 4 — Preguntas frecuentes

**¿Puedo editar la app desde GitHub?**
Sí: entrá a `index.html` en el repo → lápiz (✏️) → editá → Commit. En
≈1 minuto Pages la republica. Ideal para cambios chicos (texts de
condiciones, porcentajes); para cambios grandes, editá local y subí el
archivo.

**¿Cuánto puedo guardar?**
GitHub recomienda repos < 1 GB y bloquea archivos > 100 MB. Un respaldo
JSON anual de Pewma pesa menos de 1 MB, o sea que este esquema te dura
años sin problema.

**¿Y si quiero que la app guarde datos en la nube algún día?**
Cuando llegue el momento (Supabase), este repo se mantiene igual: la
app sigue siendo estática y solo se le agrega la sincronización. La
estructura actual no te cierra ninguna puerta.

**¿Pierdo algo si el repo es público?**
La app en sí no contiene datos: publicar `pewma` solo muestra el código.
Aun así, Private + Pages es la opción más prolija para empezar.
