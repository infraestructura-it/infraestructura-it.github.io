# CLAUDE.md — infraestructura-it.github.io
**Proyecto:** Sitio corporativo IIT  
**Repo:** `infraestructura-it/infraestructura-it.github.io`  
**Deploy:** GitHub Pages → `infraestructura-it.github.io` → `infraestructura-it.com` (Cloudflare)  
**Stack:** Vanilla HTML · CSS · JS · Sin frameworks · Sin build step  
**Última actualización:** 2026-06-26  

---

## Arquitectura del sitio

```
infraestructura-it.github.io/
├── index.html            ← Homepage
├── datacenter.html       ← Servicio: Data Center Modular
├── solar.html            ← Servicio: Energía Solar
├── redes.html            ← Servicio: Redes Empresariales
├── iot.html              ← Servicio: IoT & Automatización
├── ia.html               ← Servicio: IA & Automatización
├── casos.html            ← Portafolio de proyectos ejecutados
├── assets/
│   ├── logo-iit-core.svg ← Logo chip 1080×1080 (redes sociales / OG image)
│   ├── logo-iit-nav.svg  ← Logo horizontal compacto 260×44 (referencia)
│   └── favicon.ico
└── CLAUDE.md             ← Este archivo
```

> **Nota:** El logo del nav está incrustado **inline SVG** directamente en el `<a class="nav-logo">` de cada página HTML. No se carga como `<img src>` — esto evita una petición HTTP extra y garantiza que los colores y pines se rendericen correctamente en todos los navegadores.

---

## Identidad visual IIT

| Token | Valor | Uso |
|---|---|---|
| `--bg` | `#080b10` | Fondo global |
| `--surface` | `#0e1420` | Superficies elevadas |
| `--card` | `#131b28` | Cards de servicio |
| `--border` | `#1e2d42` | Bordes, separadores |
| `--cyan` | `#00d4ff` | Acento principal (Datacenter, IA, nav) |
| `--green` | `#10b981` | Acento Redes · pines verdes del logo |
| `--amber` | `#f59e0b` | Acento Solar |
| `--purple` | `#7c3aed` | Acento IoT |
| `--text` | `#e2e8f0` | Texto principal |
| `--muted` | `#64748b` | Texto secundario |
| `--dim` | `#334155` | Texto terciario / labels |

**Tipografía:**
- Display/Headings: `Space Grotesk` (Google Fonts) — `font-weight: 700` (reemplazó a `Syne` en v3.4)
- Monoespaciado / logo / valores técnicos: `Space Mono`
- Fallback: `DM Mono, system-ui, sans-serif`

**Color acento por página de servicio:**

| Página | Color acento | Hero chip |
|---|---|---|
| `datacenter.html` | `#00d4ff` cyan | RACK-01 ONLINE |
| `solar.html` | `#f59e0b` amber | INVERSOR 5kWp SOC 87% |
| `redes.html` | `#10b981` green | CORE SWITCH UPLINK 10G |
| `iot.html` | `#7c3aed` purple | ESP32-S3 12 NODOS ACTIVOS |
| `ia.html` | `#00d4ff` cyan | CLAUDE API TEMPERATURA 0 |

---

## Logo IIT — especificaciones

### Logo chip cuadrado `logo-iit-core.svg`
- **Uso:** Perfil de redes sociales, Instagram, LinkedIn, OG image
- **Tamaño:** 1080×1080 px (exportado con `width="1080" height="1080"`)
- **ViewBox:** `0 0 680 680`
- **Elementos:** Chip IC con pines cyan y verdes, grid interior, core circular, `IIT-CORE`, `REV.2026`, `infraestructura-it.com`
- **Leyenda:** `infraestructura-it.com` centrada bajo el chip con separador de puntos cyan

### Logo nav inline SVG
- **Uso:** `<a class="nav-logo">` en todas las páginas HTML — **incrustado inline**
- **ViewBox:** `0 0 260 44` · renderizado a `width="200" height="32"`
- **Elementos:** Chip mini con pines (cyan + verde), separador, `IIT` (segunda I en cyan), separador, `INFRAESTRUCTURA / IT · BOGOTÁ`
- **CSS nav-logo:**
  ```css
  .nav-logo { display:flex; align-items:center; text-decoration:none; line-height:0; }
  .nav-logo:hover { opacity: 0.85; }
  ```
- **Accesibilidad:** `aria-label="Infraestructura-IT — Inicio"` en el `<a>`

### Actualizar el logo en todas las páginas
Si se modifica el SVG del logo nav, hay que reemplazarlo en los **5 archivos de servicio** + `index.html` + `casos.html`. Script de reemplazo:
```powershell
# En PowerShell desde el repo
$OLD = '<a href="/index.html" class="nav-logo" aria-label="Infraestructura-IT — Inicio"><svg ...'
$NEW = '<a href="/index.html" class="nav-logo" aria-label="Infraestructura-IT — Inicio"><svg ...'  # nuevo SVG
Get-ChildItem *.html | ForEach-Object { (Get-Content $_) -replace [regex]::Escape($OLD), $NEW | Set-Content $_ }
```

---

## Estructura de cada página de servicio

```
1. <nav>              — sticky, blur, logo SVG inline + links + CTA
2. <section.hero>     — hero-chip animado + h1 + subtítulo + 2 CTAs + status bar
3. <div.stats-bar>    — 4 métricas (grid 4 col)
4. <section>          — 6 tarjetas (.services-grid) + marcas (.brands-row)
5. <section>          — Proceso 5 pasos (.proceso-grid)
6. <section>          — Tabla specs (.specs-table)
7. <section>          — CTA final (.cta-block)
8. <footer>           — copyright + email
```

---

## Componentes CSS reutilizables

| Clase | Descripción |
|---|---|
| `.nav-logo` | Contenedor del SVG inline del logo — flex, sin text-decoration |
| `.hero-chip` | Badge animado con punto pulsante, color por página |
| `.stats-bar` | Grid 4 columnas con separadores entre items |
| `.services-grid` | Grid auto-fit 280px, gap 1px (efecto cuadrícula) |
| `.svc-card` | Card servicio con hover bg |
| `.tag` / `.tag.accent` | Pill técnico, `.accent` usa color de la página |
| `.brand-pill` | Pill de marca, fondo surface |
| `.proceso-grid` | Grid 5 col para proceso numerado |
| `.specs-table` | Tabla técnica con hover row y `.val` monospace cyan |
| `.cta-block` | Banner CTA flex con texto + botones |
| `.btn-primary` | Filled con color acento de la página |
| `.btn-outline` | Outline que adopta color acento en hover |

---

## SEO

Cada página tiene `<title>`, `<meta description>` y `<meta keywords>` con términos Colombia/Bogotá. Schema.org pendiente → issue #1.

---

## Issues abiertos

| # | Descripción | Prioridad |
|---|---|---|
| #1 | Schema.org `LocalBusiness` + `Service` en todas las páginas | Alta |
| #2 | Fichas reales en `casos.html` (Proarques, JVTEL, etc.) | Alta |
| #3 | ~~Logo nav inline en `index.html` y `casos.html`~~ — **CERRADO** | ✅ |
| #4 | `og-image.png` 1200×630 usando `logo-iit-core.svg` | Media |
| #5 | Sección testimonios en homepage | Media |
| #6 | Formulario contacto funcional (Formspree) | Media |
| #7 | Sección certificaciones (RETIE, TIA-942, Uptime) | Baja |
| #8 | `prefers-reduced-motion` para animaciones | Baja |

---

## Nav unificado (desde v3.2)

Todas las páginas usan el mismo `<header class="sn">` (clases `sn-*`, CSS en `<style id="sn-css">` de cada página): logo, menú **Servicios** desplegable (5 servicios), Proyectos, Casos, Cómo trabajamos, GitHub, Chatbot, Blog, botón WhatsApp y CTA **Hablemos**. Si se cambia, cambiarlo en las 7 páginas igual.

WhatsApp: `https://wa.me/573502605543` (nav, botón flotante `.wa-float` y footers).

Apps en línea (tarjetas "Abrir app" en #github y #proyectos, y footer): ZeroTier Hub `https://hubzt.infraestructura-it.com` · Tunnel Hub `https://hub.infraestructura-it.com:8443/` · Órdenes de Servicio `https://infraestructura-it.github.io/iit-ordenes-servicio-v2/` · Electrolineras `https://cargador.infraestructura-it.com`.

Correo de contacto en toda la web: `proyectosing@infraestructura-it.com` (antes contacto@).

## Historial de cambios

### v3.6 — 2026-12-19
- **style:** Las 5 páginas de servicio usan la plantilla de la portada: fuente Inter en el texto y Space Grotesk en títulos, hero centrado con orbes, tarjetas redondeadas, botones tipo píldora, CTA y footer iguales a la home. Cada página conserva su color de acento en `--ac`
- **style:** Logo grande del hero de la home 30% más pequeño (`.brand-mark` 364px; 224px en móvil) y luego otro 30% (255px; 160px en móvil)

### v3.5 — 2026-12-19
- **feat:** `casos.html` con la misma presentación de la portada: hero con orbes y degradado, stats, tarjetas de caso estilo `.proj` (borde con color por línea), CTA y footer completo con redes

### v3.4 — 2026-12-19
- **feat:** Hero de la home con marca protagonista: wordmark INFRA/ESTRUCTURA/-IT, píldora brillante `infraestructura-it.com` y logo IIT-CORE grande dentro de un anillo de neón cyan (`.brand`, `.brand-mark`, `.ring`)
- **feat:** Logo del nav a 40px en las 7 páginas
- **feat:** Wordmark del hero fluido: `.brand-text` es contenedor (`container-type: inline-size`) y el título "INFRAESTRUCTURA-IT" va en una sola línea (`nowrap`, `9.8cqi`) y llena siempre el ancho de su columna; columnas 1fr 1fr con el logo
- **style:** Tipografía de títulos `Syne` → `Space Grotesk` en las 7 páginas; tamaños de títulos (clamp ≥1.8rem) reducidos un 30%

### v3.3 — 2026-12-19
- **feat:** Sección GitHub con las 4 plataformas destacadas (botón "Abrir app" a su dominio + enlace al repo) y debajo 4 repos recientes en vivo
- **feat:** Botón "Abrir app" en las tarjetas de #proyectos y enlaces del footer a las apps en línea

### v3.2 — 2026-12-19
- **feat:** Nav superior idéntico en las 7 páginas, con desplegable de servicios y menú móvil
- **feat:** WhatsApp +57 350 260 5543 en el nav, botón flotante y footers
- **fix:** Título del hero (1.75rem en <600px) no se desborda en móvil en las páginas de servicio

### v3.1 — 2026-12-19
- **feat:** Logo IIT-CORE de la cuenta de GitHub (`assets/logo-iit.png`) en nav de todas las páginas, footer, favicon, apple-touch-icon y `og-image.png` 1200×630 (issue #4)
- **feat:** Sección `#github` en la homepage con perfil y repos en vivo desde la API pública de GitHub (fallback estático si falla). Descripciones de respaldo en el objeto `DESC` del script
- **feat:** Íconos de redes (GitHub, Instagram, LinkedIn, YouTube) en la sección GitHub y el footer de la home; enlaces de texto en el footer de las demás páginas. Marcador `<!-- SOCIAL:whatsapp -->` pendiente
- **feat:** Schema.org `Organization` con `sameAs` de redes en la home (avance issue #1)

### v3.0 — 2026-12-19
- **feat:** `index.html` modernizado: hero con gradiente y terminal animada, bento de servicios con brillo al cursor, menú móvil
- **feat:** Sección `#proyectos` con plataformas propias: ZeroTier Hub (repo privado → "Solicitar demo"), IIT Tunnel Hub, Electrolineras, Órdenes de Servicio v2
- **feat:** Enlace "Proyectos" (`/index.html#proyectos`) en el nav de todas las páginas
- **feat:** `prefers-reduced-motion` respetado en la homepage (issue #8)
- **chore:** Fuente `Inter` para texto de cuerpo en la homepage

### v2.3 — 2026-06-26
- **feat:** `index.html` rediseñado — estilo Supabase: grid 3 cols, cards con ilustraciones animadas por servicio
- **feat:** Chip parpadeante DC, curva solar animada, pulso IoT, código IA en vivo, timeline Casos
- **feat:** Ticker de estado en tiempo real + stats bar + hero limpio
- **chore:** CLAUDE.md v2.3

### v2.2 — 2026-06-26
- **fix:** Nav de páginas de servicio unificado con index — agrega Chatbot y Blog, logo texto "Infraestructura-IT"
- **fix:** `casos.html` creado con card Proarques linkeando a `infraestructura-it.com/caso-exito-solar-offgrid-proarques/`
- **fix:** Logo del nav = texto simple "Infraestructura-**IT**" (no SVG) — coherente con index, punto 4 respetado
- **chore:** CLAUDE.md v2.2

### v2.1 — 2026-06-26
- **feat:** Logo IIT-CORE chip SVG 1080×1080 con leyenda `infraestructura-it.com` (`logo-iit-core.svg`)
- **feat:** Logo nav horizontal inline SVG en los 5 archivos de servicio (datacenter, solar, redes, iot, ia)
- **fix:** CSS `.nav-logo` actualizado para contener SVG (flex, sin text-decoration)
- **chore:** CLAUDE.md actualizado con spec completa del logo y tabla de colores por página

### v2.0 — 2026-06-26
- **feat:** Contenido real en 5 páginas de servicio (6 cards + specs + proceso + CTA)
- **feat:** Stats bar con 4 métricas por página
- **feat:** Marcas reales por servicio (Schneider, Felicity, Cisco, ESP32, Claude API...)
- **feat:** SEO meta tags en todas las páginas
- **feat:** Color acento diferenciado por página
- **chore:** CLAUDE.md inicial del proyecto

### v1.0 — 2024 (baseline)
- Hero chip animado por página, nav sticky, footer

---

## Flujo de trabajo Git (trazabilidad IIT)

```powershell
cd C:\Users\User01\OneDrive\2026-proyectos\infraestructura-it.github.io

git status
git add .
git commit -m "feat: logo IIT-CORE SVG inline en nav + leyenda infraestructura-it.com closes #3

- logo-iit-core.svg: chip 1080x1080 con infraestructura-it.com
- logo-iit-nav.svg: version horizontal compacta (referencia)
- datacenter/solar/redes/iot/ia.html: logo inline SVG en nav
- CLAUDE.md v2.1: spec logo actualizada"

git push origin main
```

---

## Notas de arquitectura

- **Sin build step:** HTML/CSS/JS plano. Sin `package.json`, bundler ni preprocesador.
- **Logo inline:** SVG del nav incrustado directamente en el HTML — cero peticiones extra, funciona offline.
- **Fuentes:** Google Fonts (`Syne` + `Space Mono`). Fallback sistema mantiene legibilidad.
- **Deploy automático:** `push` a `main` → GitHub Pages actualiza en ~30 segundos.
- **DNS:** Cloudflare CNAME `infraestructura-it.com` → `infraestructura-it.github.io`.
- **Chatbot:** `/iit-chatbot/` es subdirectorio independiente, no afectado.

---

*Mantenido por Jairo Sepúlveda — IIT Director General — jairo@infraestructura-it.com*
