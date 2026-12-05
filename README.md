# Clínica La Aurora: sitio web

Sitio **100 % estático** de Clínica La Aurora (antes Lima Natural Health Clinic), hecho con **Next.js 15 + TypeScript**. Sigue la estructura del sitio actual de la clínica, con mejor diseño, mejor rendimiento y animaciones con three.js y anime.js.

```
Inicio ─┬─ Servicios ── /servicios/[servicio]/ ──┐
        ├─ Staff de profesionales ── /staff-de-profesionales/[profesional]/ ─┼─► Agendar cita (/reservar/) ─► WhatsApp
        ├─ Contacto (canales · formulario · sede) ─┘
        └─ Libro de Reclamaciones (+ hoja imprimible)
```

- **No hay servidor ni base de datos.** `npm run build` genera la carpeta `out/` (HTML, CSS, JS e imágenes), que se publica en el hosting cPanel de GoDaddy.
- **Las citas no se guardan en la web.** La reserva y el formulario de contacto abren WhatsApp con el mensaje ya armado, y la clínica confirma por ese chat.
- **Animaciones:**
  - Carrusel de banners con fundido.
  - Ola de partículas 3D bajo el titular del inicio y en los perfiles.
  - Partículas que cambian de forma en "¿Por qué elegirnos?".
  - Apariciones al hacer scroll, botones magnéticos y tarjetas con inclinación.

---

## 1. Puesta en marcha

| Herramienta | Versión |
|---|---|
| Node.js | 20 o superior (22 recomendado, ver `.nvmrc`) |

```bash
npm install
npm run dev        # http://localhost:3000
```

| Script | Para qué sirve |
|---|---|
| `npm run dev` | Desarrollo con recarga en caliente |
| `npm run build` | Genera el sitio estático en `out/` |
| `npm run preview` | Sirve `out/` en local para revisarlo como en el hosting |
| `npm test` | Tests unitarios de la lógica (Vitest) |
| `npm run test:e2e` | Compila y prueba el sitio en el navegador (Playwright, escritorio y móvil) |
| `npm run check` | Tipos + lint + tests unitarios (lo mismo que corre GitHub Actions) |

> No ejecutes `npm run dev` y `npm run build` a la vez: los dos escriben en `.next/` y se corrompen entre sí.

## 2. Arquitectura

Es una arquitectura por capas que sigue SOLID. Cada capa solo depende de las que están por debajo:

```
app/           CONTROLADORES  rutas delgadas: piden datos a los servicios y componen la vista
  │
components/    VISTA          componentes React por funcionalidad (sin lógica de negocio)
hooks/                        hooks de cliente reutilizables (disponibilidad, animación)
  │
services/      NEGOCIO        catálogo (servicios, reseñas), staff, agenda, mensajes de WhatsApp
  │
repositories/  DATOS          interfaces + implementaciones (hoy en memoria / agenda simulada)
  │
data/          CONTENIDO      servicios, staff, reseñas y textos institucionales (lo que edita la clínica)
models/        DOMINIO        tipos (Service, Doctor, Review…) + esquemas zod (reserva, contacto)
config/        CONFIGURACIÓN  datos de la clínica, horario, rutas, variables de entorno
utils/         UTILIDADES     funciones puras (fechas, texto, formato, .ics, WhatsApp)
lib/           INFRA CLIENTE  motores de animación (three.js, anime.js) y analítica
```

```
src/
├── app/
│   ├── layout.tsx                         fuentes (Poppins, Lato, Cinzel), SEO por defecto
│   ├── (site)/                            páginas con barra superior, menú, pie y WhatsApp flotante
│   │   ├── page.tsx                       Inicio
│   │   ├── servicios/  servicios/[slug]/  Índice y una página por servicio
│   │   ├── staff-de-profesionales/  …/[slug]/   Staff y un perfil por profesional
│   │   ├── contacto/                      Canales (#agendar), formulario (#escribenos), sede (#sede)
│   │   └── libro-de-reclamaciones/
│   ├── (checkout)/reservar/               Agendar cita (cabecera mínima)
│   ├── (print)/libro-de-reclamaciones/hoja/   Hoja de reclamación imprimible
│   └── sitemap.ts · robots.ts · not-found.tsx
├── components/
│   ├── home/ (HeroSlider, WelcomeIntro, sections/)   services/   staff/   profile/
│   ├── booking/ (BookingFlow, useBookingForm, steps/)  contact/  complaints/  reviews/
│   ├── doctors/  availability/  layout/  brand/  ui/  seo/  motion/  three/
├── hooks/  services/ (+ container.ts)  repositories/  models/  data/  config/  utils/  lib/
tests/e2e/                                 pruebas Playwright
```

**Reglas que mantienen el orden:**

1. **Inversión de dependencias.** Los servicios reciben sus repositorios por parámetro y nunca importan una implementación concreta. La conexión se hace en dos puntos de composición:
   - `services/container.ts`: catálogo y staff. Lo usan las páginas al compilar y lleva `server-only`.
   - `hooks/useAvailability.ts`: horarios. Se calculan en el navegador porque dependen de la hora actual.
2. **Las páginas no tienen lógica**: piden a los servicios y pasan datos por props.
3. **Los componentes no leen `data/` de servicios, staff ni reseñas**: los reciben por props. Solo leen textos institucionales fijos de `data/clinic.ts`.
4. **Todo lo que depende de "ahora"** (próxima cita, "Atiende hoy") se calcula tras montar el componente. El HTML estático muestra un estado de carga, así que no hay errores de hidratación.
5. **Los parámetros de URL** (`?servicio=`, `?medico=`…) se leen en el navegador con `useSearchParams` dentro de `<Suspense>`.
6. **Una sección por archivo**, para que cada página cargue solo el JavaScript que usa (la escena 3D solo se carga donde aparece).

## 3. Cómo editar el contenido

| Qué | Dónde |
|---|---|
| Teléfonos, **WhatsApp** (citas y consultas), correo, dirección, redes | `src/config/site.ts` (`SITE`) |
| Horario de atención (pie, contacto y agenda) | `src/config/site.ts` (`OPENING_HOURS`) |
| Razón social, RUC y domicilio del Libro de Reclamaciones | `src/config/site.ts` (`SITE.legal`) |
| Servicios: textos, condiciones que atiende, protocolos, imagen | `src/data/services.ts` |
| Staff: bio, CMP/RNE, experiencia, especialidades, servicios que atiende | `src/data/doctors.ts` |
| Horario de atención de cada profesional (su agenda solo ofrece esas horas; sin horario propio usa el de la clínica) | `src/data/schedules.ts` |
| Reseñas de Google y cantidad total | `src/data/reviews.ts` (o el widget de Trustindex, ver abajo) |
| Banners del carrusel, galería, respaldo, "por qué elegirnos", recomendaciones | `src/data/clinic.ts` |
| Colores y tipografías | `tailwind.config.ts` y `src/app/layout.tsx` |
| Dominio público | `.env.production` (`NEXT_PUBLIC_SITE_URL`) |

- **Imágenes:** viven en `public/images/` (`banners/`, `staff/`, `clinic/`, `respaldo/`) en formato WebP optimizado. Como no hay optimizador de imágenes en el servidor, comprime antes de subir:
  - Banners: 1600×800, más una versión de 800×400 para móvil.
  - Retratos: 720×900.
  - Fotos: 1200×900.
- **Añadir un servicio o profesional:** copia un bloque en su archivo de `data/`. El `slug` será su URL. Relaciónalos con `serviceSlugs` en el profesional; un test avisa si una relación queda rota.
- **Reseñas:** usa solo reseñas reales y verificables (Google). Nunca inventes testimonios.
- **Reseñas sincronizadas con Trustindex:** en su panel, crea un widget de reseñas de Google con diseño de **una fila en carrusel** y copia el código `<script src="https://cdn.trustindex.io/loader.js?ID">`. Pega solo el `ID` en `.env.production` como `NEXT_PUBLIC_TRUSTINDEX_WIDGET_ID=ID`, haz commit y push. El widget reemplaza a las reseñas de `data/reviews.ts` en el inicio y en las páginas de servicio. Para volver a las reseñas fijas, deja la variable vacía. En un sitio que no es WordPress, como este, mostrar el widget requiere un plan pago de Trustindex.

## 4. Reserva y contacto por WhatsApp

- **`/reservar/`** sigue 4 pasos:
  1. Servicio.
  2. Profesional, solo los que atienden ese servicio.
  3. Fecha y hora.
  4. Nombre y DNI opcional, con consentimiento.

  Al confirmar abre `wa.me/<SITE.whatsapp.booking>` con el servicio, el profesional, la fecha completa y los datos. Llega con todo preseleccionado desde un servicio, un perfil o una tarjeta.
- **"Agenda aquí"**, en cada servicio, abre WhatsApp con el nombre del servicio ya escrito.
- **El formulario de contacto** valida los datos y abre WhatsApp (`SITE.whatsapp.general`) con la consulta.
- **Horarios:** son **simulados** pero siempre dentro del horario de atención (`repositories/availability.repository.ts`). Para conectar una agenda real, crea otra implementación de `AvailabilityRepository` y cámbiala en `hooks/useAvailability.ts`.

## 5. Libro de Reclamaciones

La página `/libro-de-reclamaciones/` (enlazada desde el pie) incluye:
- Los canales de atención (WhatsApp y correo).
- La **hoja de reclamación imprimible**, que se puede guardar como PDF, en `/libro-de-reclamaciones/hoja/`.
- El texto legal (DS 002-2019-SA).

Los datos del proveedor salen de `SITE.legal`. **Complétalos antes de publicar** (ver checklist).

## 6. Publicar en GoDaddy (cPanel)

Dominio: **https://www.clinicalaaurora.com** (`.env.production`). La versión sin `www` redirige a la de `www`
(`public/.htaccess`).

**Cada publicación (manual):**

1. Compila: `npm run build`. Genera `out/` con el dominio de `.env.production`.
2. Comprime el **contenido** de `out/`, no la carpeta, con el archivo oculto `.htaccess` incluido (PowerShell; usa
   el `tar` de Windows, el de Git Bash no crea .zip):
   ```powershell
   cd out; tar.exe -a -cf ..\clinica-aurora-sitio.zip (Get-ChildItem -Force -Name); cd ..
   ```
3. En **cPanel › Administrador de archivos › public_html**:
   - Activa **Configuración › Mostrar archivos ocultos**.
   - La primera vez, borra lo que traiga GoDaddy (p. ej. `default.html`). Deja `.well-known` y `cgi-bin` si existen.
   - **Cargar** el `.zip` → clic derecho › **Extraer** en `public_html` (acepta sobrescribir) → borra el `.zip`.
4. Abre el sitio con Ctrl + F5 para evitar la caché.

**Una sola vez, SSL:**

1. **cPanel › Estado SSL/TLS** (o *SSL/TLS Status*): marca `clinicalaaurora.com` y `www.clinicalaaurora.com` ›
   **Run AutoSSL**. Si tu plan no lo trae, actívalo desde **Mis productos › Certificados SSL** de GoDaddy.
2. Cuando `https://www.clinicalaaurora.com` abra con candado, descomenta en `public/.htaccess` las 3 líneas de
   **Forzar HTTPS** y la de `Strict-Transport-Security`, compila y vuelve a subir.

**DNS:** si el dominio y el hosting están en la misma cuenta de GoDaddy, ya apuntan solos. Si no, en
**Dominio › DNS** el registro `A @` debe tener la IP compartida del hosting (cPanel › panel derecho, *IP compartida*)
y `CNAME www` → `@`.

`public/.htaccess` configura la página 404, bloquea archivos ocultos, añade cabeceras de seguridad y define la caché.
La acción de GitHub (`.github/workflows/deploy.yml`) verifica y compila en cada push y deja una copia de `out/` en la
rama `deploy`.

### Demo en Netlify

Para mostrar el sitio (y probar la reserva) antes de tener el dominio. Todo se configura en `netlify.toml`:

1. En Netlify: **Add new site › Import an existing project › GitHub** y elige este repositorio.
2. Rama **`main`**. Netlify lee el comando y la carpeta (`out`) de `netlify.toml`; no cambies nada y pulsa **Deploy**.
3. Opcional: **Site configuration › Change site name** (p. ej. `clinica-aurora-demo` → `clinica-aurora-demo.netlify.app`).

Cada `git push` a `main` actualiza la demo. Detalles:

- Compila con `NEXT_PUBLIC_SITE_URL` = URL de la demo, así las canónicas, el sitemap y la vista previa al compartir apuntan a ella.
- Envía `X-Robots-Tag: noindex`: Google no indexa la demo.
- La reserva y los formularios abren WhatsApp hacia los **números reales** de la clínica (`SITE.whatsapp`): avisa a quien la pruebe.

## 7. SEO, accesibilidad y rendimiento

- **SEO:**
  - Un H1 real por página. El texto de los banners también se describe en su `alt`.
  - Metadatos por página, `sitemap.xml`, `robots.txt` e imagen para redes (`public/og.jpg`).
  - Datos estructurados `schema.org/Physician` en cada perfil, escapados contra inyección.
- **Accesibilidad:**
  - El carrusel se pausa al pasar el mouse o con el foco, y tiene controles etiquetados.
  - Menú móvil real, foco visible y errores de formulario anunciados.
  - Se respeta "reducir movimiento".
- **Rendimiento:**
  - Imágenes en WebP (unos 1,2 MB en total frente a los 35 MB del material original).
  - El banner de móvil pesa la mitad.
  - Cada página carga solo el JavaScript que usa.

## 8. Tests

- **`npm test`** (Vitest, 36 tests) cubre:
  - Reglas de agenda: domingos, margen de hoy y horas dentro del horario de atención.
  - Mensajes de WhatsApp y preselección desde la URL.
  - Búsqueda del staff, el catálogo y la integridad de los datos: ningún servicio sin profesional ni relación rota.
- **`npm run test:e2e`** (Playwright, escritorio y móvil) recorre todas las páginas:
  - Revisa el H1, que no haya elementos invisibles, scroll horizontal ni errores de consola.
  - Prueba el carrusel, el menú, los filtros del staff, la reserva completa hasta WhatsApp, el formulario de contacto y el Libro de Reclamaciones.
  - Usa el Chrome instalado y el puerto 4319.

## 9. Checklist antes de publicar

- [ ] **Razón social, RUC y domicilio** del Libro de Reclamaciones (`SITE.legal`). El formato que enviaron decía "ATMA PULSE CLINIC E.I.R.L.", con domicilio en Jesús María: confirmar si es la razón social correcta.
- [x] Dominio definitivo en `.env.production` (`www.clinicalaaurora.com`).
- [ ] Confirmar qué WhatsApp recibe citas (`SITE.whatsapp.booking`) y cuál consultas (`general`).
- [ ] Correo corporativo con el dominio nuevo, p. ej. `@clinicalaaurora.com` (hoy `admin@limanaturalhealth.com`).
- [ ] Página de política de privacidad enlazada (`components/booking/steps/PatientStep.tsx`, `TODO`).
- [ ] Renombrar la ficha de Google ("Lima Natural Health Clinic") para que las reseñas aparezcan con la marca nueva.
- [ ] Nombres de los dos retratos sin identificar del material (uniforme verde y uniforme beige), si se suman al staff.
- [ ] GA4 o Meta Pixel, si se quiere medir (`lib/analytics.ts`).
