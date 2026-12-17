# Monarka TECH — Documento compartido de trabajo

Este archivo es la fuente compartida de contexto, coordinación y continuidad para el trabajo de **Codex**, **Claude** y Rubén en el sitio web y las herramientas internas de Monarka TECH.

> Regla principal: antes de comenzar una tarea, leer este documento completo. Al terminar una sesión de trabajo, actualizar las secciones `Estado actual`, `Tablero`, `Decisiones` y `Bitácora` según corresponda.

## 1. Visión del proyecto

Monarka TECH es un socio tecnológico para negocios en etapa temprana y en crecimiento. El sitio debe presentar a la empresa, convertir visitantes en prospectos y mostrar productos propios, comenzando con CATA.

**Marca:** Monarka TECH  
**Lema:** Sueña Grande. Transforma Completo. Vuela Más Lejos.  
**Ubicación mostrada:** El Paso, Texas  
**Idioma principal:** Español  
**Producto insignia:** CATA, diario social de alta cocina

## 2. Objetivos compartidos

1. Mantener y mejorar el sitio público de Monarka TECH.
2. Construir páginas y herramientas útiles para clientes y operaciones internas.
3. Mantener una experiencia visual consistente, rápida, accesible y adaptable a móvil.
4. Trabajar de forma incremental sin borrar cambios de Rubén ni del otro asistente.
5. Documentar decisiones importantes para evitar trabajo duplicado o contradictorio.

## 3. Estado actual

**El sitio ya NO es HTML estático.** Es una app Next.js 16 (App Router) + TypeScript + Tailwind v4 + shadcn/ui + Framer Motion, desplegada en Cloudflare Pages (proyecto `monarka-tech`) y en vivo en `monarka.tech`. Los archivos `home.html`, `cata.html`, `privacy.html`, `index.html`, `waiting.html`, `assets/` (raíz) y `CNAME` fueron eliminados del repo — ya no existen, ya no son la fuente de verdad.

### Rutas conocidas (app/)

| Ruta | Propósito | Estado |
|---|---|---|
| `/` | Home Monarka TECH | Terminada |
| `/about`, `/contact`, `/products`, `/services` | Páginas Monarka | Terminada (Services con placeholder) |
| `/products/cata` | Landing CATA — ahora con la identidad visual real de la app (terracota/parchment/Fraunces) y una demo interactiva de teléfono | Terminada, en refinamiento activo |
| `/products/cata/{support,faq,terms,delete-account}` | Placeholders CATA | Pendiente contenido real |
| `/products/cata/privacy` | Redirige a `/legal/privacy` | Terminada |
| `/legal`, `/legal/privacy`, `/legal/terms` | Legal (tema azul, sin cambios) | Privacy terminada, Terms placeholder |

### Infraestructura conocida

- Next.js 16, `output: 'export'` (sitio 100% estático, sin backend).
- Cloudflare Pages conectado a GitHub (`Monarka-Tech-repo/Monarka-tech`, rama `main`) — cada push a `main` dispara un deploy automático.
- Dominio `monarka.tech` en Cloudflare (nameservers movidos, zona activa, dominio personalizado agregado al proyecto Pages).
- Formularios de contacto vía Formspree — **aún no configurado** (ver Handoff H-002).
- Assets reales en `public/assets/`, comprimidos.

### Próximo foco

- [ ] Formspree: crear cuenta + 2 forms, configurar `NEXT_PUBLIC_FORMSPREE_DINER` / `NEXT_PUBLIC_FORMSPREE_RESTAURANT` en Cloudflare Pages.
- [ ] Google Places API: crear key restringida y dársela a Claude/Codex para el autocomplete de búsqueda en la demo de Explore.
- [ ] Seguir refinando la demo interactiva de CATA (`/products/cata`) para que coincida con la estructura real de `D:\CATA\CATA_App\src\screens\*` — ver Handoff H-002.
- [ ] Contenido real pendiente: Services, CATA FAQ/Terms/Support/Delete-Account, Legal Terms.

## 4. Tablero de trabajo

Usar una fila por tarea. Una tarea solo puede tener un responsable activo.

| ID | Prioridad | Tarea | Responsable | Estado | Archivos previstos | Última actualización |
|---|---|---|---|---|---|---|
| M-001 | Alta | Definir el siguiente entregable con Rubén | Sin asignar | Terminada | — | 2026-07-11 |
| M-002 | Alta | Migrar el sitio estático (HTML) a Next.js/React/TypeScript/Tailwind, IA multi-página (Home/Products/Services/About/Contact/Legal), deploy Cloudflare Pages | Claude | Terminada | app/, components/, content/, lib/, public/, next.config.ts, package.json | 2026-07-12 |
| M-003 | Alta | Cutover de despliegue: crear proyecto Cloudflare Pages, mover dominio monarka.tech, borrar los .html viejos y assets/ raíz | Claude + Rubén | Terminada (dominio en vivo; falta Formspree, ver M-005) | — | 2026-07-12 |
| M-004 | Alta | Rebrand de CATA: reemplazar el tema neon/cyberpunk inventado por la identidad real de la app (terracota/parchment/Fraunces+Plus Jakarta Sans+Caveat) + demo interactiva de teléfono (Explore/Feed/Log/My Menu/Perfil) sin login | Claude | En curso | app/products/cata/**, components/demo/**, components/sections/cata-*.tsx, content/cata.ts, content/demo.ts, app/globals.css | 2026-07-12 |
| M-005 | Media | Configurar Formspree (cuenta + 2 forms + env vars en Cloudflare Pages) | Sin asignar (requiere a Rubén) | Pendiente | Cloudflare Pages → Settings → Environment variables | 2026-07-12 |
| M-006 | Media | Google Places API para autocomplete en la búsqueda de Explore (dentro de la demo de CATA) | Sin asignar (requiere key de Rubén, restringida a monarka.tech + Places API únicamente) | Pendiente | components/demo/demo-explore.tsx | 2026-07-12 |
| M-007 | Alta | Reconstruir `/products/cata` como página informativa simple y completar Privacidad, Términos y FAQ de CATA | Codex | Terminada | app/products/cata/**, components/layout/site-header.tsx | 2026-08-01 |
| M-008 | Alta | Rediseñar la homepage con dirección editorial premium, movimiento accesible y CATA como caso destacado | Codex | Terminada | app/(bare)/page.tsx, app/globals.css, components/sections/monarka-home-sections.tsx, components/effects/** | 2026-08-03 |
| M-009 | Alta | Versión en inglés del sitio (`/en`, `/en/studio`): diccionarios es/en, hreflang, sitemap bilingüe, selector de idioma | Claude | En revisión (Rubén revisa el tono del copy en inglés) | app/**, lib/i18n/**, lib/fonts.ts, components/sections/**, components/layout/**, components/effects/background-music.tsx | 2026-10-21 |
| M-010 | Alta | Bot de WhatsApp que agenda llamadas de descubrimiento en Google Calendar (Cloudflare Worker + Claude) | Claude | En curso (código listo; falta que Rubén cree cuentas Meta/Google/Anthropic y despliegue) | whatsapp-bot/** | 2026-11-03 |
| M-011 | Alta | Mejorar contenido del sitio: servicios, nosotros/equipo, trabajo/proyectos, contacto/FAQ | Claude | Pendiente (requiere información de Rubén) | lib/i18n/**, components/sections/** | 2026-11-03 |
| M-012 | Media | Sección "Cobranza y pagos por WhatsApp" en /automatizacion (ES/EN) + demo interactivo genérico de Monarka Recauda en `/demos/cobranza-whatsapp/` | Claude | Terminada (push a main 2026-12-17) | components/sections/monarka-automation-sections.tsx, lib/i18n/{es,en}.ts, public/demos/cobranza-whatsapp/, public/assets/automation/ | 2026-12-17 |

Estados permitidos: `Pendiente`, `En curso`, `Bloqueada`, `En revisión`, `Terminada`.

## 5. Protocolo para Codex y Claude

### Antes de editar

1. Leer este documento y comprobar el estado del repositorio.
2. Elegir una tarea `Pendiente` o continuar una tarea propia `En curso`.
3. Escribir el nombre del responsable, cambiarla a `En curso` y anotar los archivos previstos.
4. Revisar esos archivos antes de modificarlos; no asumir que siguen iguales que en una sesión anterior.
5. Si otra tarea activa toca los mismos archivos, coordinar mediante una nota en `Handoffs` antes de editar.

### Durante el trabajo

- Hacer cambios pequeños y enfocados en la tarea asignada.
- No revertir ni reformatear código ajeno sin necesidad directa.
- No eliminar archivos, contenido o funciones sin autorización explícita de Rubén.
- Mantener HTML semántico, diseño responsive y accesibilidad básica.
- No incluir secretos, credenciales, datos privados ni claves de API en el repositorio.
- Evitar dependencias nuevas salvo que aporten valor claro y queden documentadas.
- Si cambia el alcance, actualizar primero el tablero.

### Al terminar

1. Probar el cambio en proporción a su riesgo y registrar cómo se verificó.
2. Actualizar el estado de la tarea.
3. Añadir una entrada breve a `Bitácora`.
4. Registrar decisiones duraderas en `Decisiones`.
5. Si queda trabajo, escribir un handoff preciso para el siguiente asistente.

## 6. Límites de responsabilidad

- **Rubén:** define prioridades, aprueba cambios de negocio, marca, contenido sensible, costos y publicación.
- **Asistente responsable:** implementa y verifica la tarea que tomó en el tablero.
- **Asistente revisor:** puede revisar una tarea en `En revisión`, pero no rehacerla silenciosamente; documenta hallazgos y cambios.
- Ningún asistente publica, compra servicios, envía mensajes externos ni modifica sistemas fuera de este proyecto sin autorización explícita.

## 7. Estándares del proyecto

### Experiencia y contenido

- Español natural y profesional como idioma predeterminado.
- Conservar la personalidad futurista y tecnológica de Monarka sin sacrificar legibilidad.
- Cada página debe tener un objetivo y una llamada a la acción claros.
- No inventar testimonios, métricas, clientes, precios o capacidades de la empresa.

### Código

- Preferir soluciones simples compatibles con el sitio estático actual.
- Reutilizar patrones, variables y componentes existentes antes de duplicarlos.
- Comprobar al menos vista móvil y escritorio cuando se cambie la interfaz.
- Mantener navegación por teclado, contraste razonable, textos alternativos y respeto por `prefers-reduced-motion` cuando aplique.
- Documentar cualquier servicio externo, variable de entorno o paso de despliegue requerido.

### Criterio de terminado

Una tarea se marca `Terminada` solamente cuando:

- Cumple el resultado solicitado.
- No rompe las páginas relacionadas de forma evidente.
- Se verificó y la verificación quedó registrada.
- El tablero y la bitácora están actualizados.
- No quedan decisiones importantes ocultas en la conversación de un asistente.

## 8. Decisiones

Registrar aquí decisiones que deban sobrevivir a una sesión. No borrar decisiones anteriores; si una cambia, marcarla como reemplazada y enlazar su ID nuevo.

| ID | Fecha | Decisión | Motivo | Aprobó |
|---|---|---|---|---|
| D-001 | 2026-07-11 | Usar este archivo como fuente compartida de coordinación entre Codex y Claude. | Evitar contexto perdido, trabajo duplicado y ediciones conflictivas. | Rubén solicitó el documento |
| D-002 | 2026-07-11 | Migrar el sitio de HTML estático a Next.js/React/TypeScript/Tailwind + shadcn/ui + Framer Motion, reemplazando el repo en su lugar (mismo repo, mismo historial). Deploy en Cloudflare Pages (Git integration, `output: 'export'`, sin backend). IA multi-página según `Monarka_Overnight_AI_Kit/rules/15_WEBSITE_STRUCTURE.txt`: Home / Products / Services / About / Contact / Legal, CATA anidado en `/products/cata` con Support, FAQ, Privacy, Terms, Delete Account. Formularios usan Formspree (o similar) en vez de rutas API propias. Páginas sin contenido real (Services, CATA FAQ/Terms/Support/Delete-Account, Legal Terms) se crean con placeholder visible "contenido pendiente" — no se inventa texto legal ni comercial. | Fase 2 del rediseño ya confirmada por Rubén (ver memoria de Claude); calidad/escala tipo Apple-Linear-Vercel para presentación a inversionistas. | Rubén (confirmó en sesión 2026-07-11) |
| D-003 | 2026-07-12 | Cutover completo a Cloudflare Pages: nameservers movidos, proyecto `monarka-tech` conectado a GitHub, dominio personalizado `monarka.tech` agregado y activo. Se eliminó el proyecto Pages duplicado `monarkatech` (creado por error en un primer intento). Se borraron del repo los archivos estáticos viejos y `assets/` raíz una vez confirmado que Cloudflare servía el sitio nuevo correctamente. | GitHub Pages ya no es necesario; un solo proyecto Pages evita confusión. | Rubén (en sesión, paso a paso vía dashboard + Claude usando la API de Cloudflare con un token que Rubén generó) |
| D-004 | 2026-07-12 | Reemplazar el tema "neon/cyberpunk" de `/products/cata` (Orbitron, negro puro, naranja neón) — que era una invención sin relación con la app real — por la identidad visual real de CATA, tomada directamente de `D:\CATA\CATA_App\src\theme\index.js`: terracota (#B8442A) + parchment/crema + Fraunces (serif) + Plus Jakarta Sans + Caveat (manuscrita). Monarka TECH (negro/naranja) y el tema Legal (azul) no cambian. La demo interactiva de teléfono en `/products/cata` (Explore/Feed/Log/My Menu/Perfil) también se reconstruyó para reflejar la estructura real de las pantallas (`FeedScreen.js`, `ExploreScreen.js`, `MyMenuScreen.js`) y el set de íconos real (`assets/icons/modern/*.svg`), no aproximaciones genéricas. | Rubén notó repetidamente que el GUI no coincidía con la app real; la causa raíz era que el tema original del sitio nunca se basó en el diseño real de la app. | Rubén (en sesión 2026-07-12, iterando sobre capturas y código fuente real) |
| D-005 | 2026-08-01 | Simplificar `/products/cata` a una página informativa editorial, sin demo interactiva, con estado del producto y acceso directo a privacidad, términos, FAQ, soporte y eliminación de cuenta. | Rubén solicitó limpiar y rehacer la sección CATA desde cero como página de información. | Rubén |
| D-007 | 2026-10-21 | Sitio bilingüe: español en la raíz (`/`, `/studio`), inglés con prefijo (`/en`, `/en/studio`). Sin librería i18n: diccionarios tipados en `lib/i18n/es.ts` (fuente de la forma) y `lib/i18n/en.ts`; `localePath()` arma URLs por idioma. Dos layouts raíz (`app/(es)/layout.tsx`, `app/(en)/en/layout.tsx`) que comparten `components/layout/root-document.tsx`, para que `<html lang>` sea correcto en el export estático. Cada página declara canonical + hreflang (`localeAlternates`) y el sitemap lista ambos idiomas. Sin redirección automática por idioma del navegador (Google la desaconseja y el export estático no tiene servidor). Texto nuevo de cualquier página va en ambos diccionarios, nunca directo en el componente. | SEO en búsquedas en inglés (mercado bilingüe de El Paso) sin cambiar las URLs en español ya indexadas. | Rubén (pidió la versión en inglés, 2026-10-21) |
| D-008 | 2026-11-03 | Fondo del sitio Monarka cambia de negro (#050505) a blanco: home, Studio, FAQ, footer, pantalla de carga y tema `monarka` en globals.css. Las secciones de color (About azul, Work/Start crema, panel terracota de CATA) se mantienen. La navegación deja `mix-blend-difference` y pasa a barra blanca translúcida con el logo de fondo transparente (`monarka-logo-transparent.png`) para que el logo no se invierta a naranja. Reemplaza la parte "oscura" de D-006. | Rubén pidió fondo blanco. | Rubén (2026-11-03) |
| D-006 | 2026-08-03 | La homepage adopta una dirección editorial oscura y project-first: tipografía de gran escala, manifiesto en movimiento, CATA como caso principal, capacidades en lista y CTA directo; el diagrama anterior deja de formar parte de la ruta pública. | La composición anterior repetía tarjetas informativas y no alcanzaba la calidad ni jerarquía de las referencias aprobadas. | Rubén |

## 9. Handoffs

Añadir handoffs activos arriba de los anteriores usando este formato:

```text
### H-000 — Título breve
- De: Codex/Claude
- Para: Codex/Claude/Rubén
- Tarea: M-000
- Estado: qué ya funciona
- Pendiente: siguiente acción concreta
- Archivos: rutas relevantes
- Verificación: pruebas realizadas y resultado
- Riesgos/preguntas: decisiones que todavía necesita Rubén
```

### H-002 — Cutover terminado, CATA rebrandeado; sesión pausada a media tarea de la demo
- De: Claude
- Para: Codex/Claude (quien retome mañana) y Rubén
- Tarea: M-003 (terminada) / M-004 (en curso) / M-005, M-006 (pendientes, requieren a Rubén)
- Estado:
  - **Cutover completo.** `monarka.tech` sirve la app Next.js en vivo desde Cloudflare Pages (proyecto `monarka-tech`). Los archivos estáticos viejos ya no existen en el repo (ver D-003). Confirmado con capturas y checks de HTTP en la sesión.
  - **CATA rebrandeado.** `/products/cata` y sus subrutas ya no usan el tema neon/cyberpunk inventado — usan la paleta y tipografía reales de la app (ver D-004). `SiteHeader`/`SiteFooter` ahora son theme-aware (`theme="cata"` muestra el badge/wordmark real de CATA en vez del logo de Monarka).
  - **Demo interactiva construida y en refinamiento.** `/products/cata` tiene un mockup de teléfono completamente interactivo (`components/demo/`) sin login: tabs Explore/Feed/Log/My Menu/Perfil con los íconos SVG reales de la app (`components/demo/cata-icons.tsx`, copiados de `assets/icons/modern/*.svg`, no un ícono genérico). Feed reconstruido como las secciones horizontales reales (Amigos, Restaurantes, Más Visitados, Favoritos) en vez de un feed vertical estilo Instagram. Explore tiene los tabs reales (Para ti/Ranking/Comunidad/Feed/Amigos). My Menu tiene los category pills reales (Fraunces itálica, cápsula noir/roja). El flujo de "Log Dish" es realmente funcional: calificar con estrellas, escribir un nombre, guardar, y el platillo aparece al instante en My Menu — todo con datos de demo, sin backend.
  - Rubén dio feedback iterativo varias veces ("no coincide") hasta que se comparó directamente contra el código fuente real en `D:\CATA\CATA_App\src\screens\*.js` en vez de aproximar de memoria — ahí fue cuando por fin coincidió.
- Pendiente para la próxima sesión:
  1. **Formspree** (M-005): Rubén debe crear la cuenta + 2 forms y darle los IDs a quien continúe, para configurar `NEXT_PUBLIC_FORMSPREE_DINER`/`NEXT_PUBLIC_FORMSPREE_RESTAURANT` en Cloudflare Pages vía API o dashboard.
  2. **Google Places API** (M-006): Rubén va a crear una API key **separada** de la que ya usa la app móvil (`EXPO_PUBLIC_GOOGLE_MAPS_API_KEY`), restringida a referrer `monarka.tech/*` y solo "Places API (New)". Con esa key, cablear autocomplete (solo autocomplete, no Place Details — decisión ya tomada) en la barra de búsqueda de `components/demo/demo-explore.tsx`.
  3. Seguir subiendo la fidelidad de la demo si Rubén sigue viendo diferencias — el método que funcionó fue: pedirle captura o señalar la sección exacta, luego leer el archivo real correspondiente en `D:\CATA\CATA_App\src\screens\` (o `src\components\`, `src\theme\index.js`) en vez de adivinar.
  4. Sigue pendiente: contenido real para Services, CATA FAQ/Terms/Support/Delete-Account, Legal Terms (nadie ha inventado nada, siguen con placeholder).
- Archivos: `components/demo/**`, `components/sections/cata-*.tsx`, `components/layout/site-header.tsx`, `components/layout/site-footer.tsx`, `content/cata.ts`, `content/demo.ts`, `app/globals.css`, `app/products/cata/**`
- Verificación: `npm run build` y `npm run lint` limpios en cada paso; cada cambio se verificó visualmente en navegador headless (Playwright) contra `localhost:3000` y luego contra `monarka.tech` en vivo tras cada deploy; el flujo de Log Dish se probó interactuando de verdad (escribir, calificar, guardar, verificar que aparece en My Menu).
- Riesgos/preguntas: Un token de API de Cloudflare (permisos Pages:Edit + Zone DNS:Edit, sin acceso de cuenta completo) se usó durante la sesión para automatizar el setup — Rubén dijo que lo revocaría/rotaría después de terminar todo el trabajo de Cloudflare. Confirmar si ya lo hizo antes de asumir que sigue válido.

### H-001 — Migración Next.js lista para revisión; falta cutover de despliegue
- De: Claude
- Para: Rubén (y Codex si continúa el trabajo)
- Tarea: M-002 (código) / M-003 (cutover, nueva)
- Estado: App Next.js 16 + TS + Tailwind v4 + shadcn/ui + Framer Motion completa en 14 rutas (`/`, `/about`, `/contact`, `/products`, `/products/cata` + 5 subrutas, `/legal` + 2 subrutas, `/services`). `npm run build` y `npm run lint` pasan limpio. Contenido real (home, CATA, política de privacidad) migrado verbatim; páginas sin copy real (Services, CATA FAQ/Terms/Support/Delete-Account, Legal Terms) muestran placeholder "contenido pendiente" visible. Assets comprimidos (logo 638KB→106KB). SEO base añadida (metadata por ruta, sitemap.xml, robots.txt, favicons reales, manifest). `public/_redirects` cubre las URLs viejas de GitHub Pages.
- Pendiente: (1) Rubén crea el proyecto Cloudflare Pages y conecta este repo; (2) Rubén mueve el dominio monarka.tech de GitHub Pages a Cloudflare Pages; (3) Rubén crea cuenta Formspree y llena `NEXT_PUBLIC_FORMSPREE_DINER` / `NEXT_PUBLIC_FORMSPREE_RESTAURANT` en las variables de entorno de Cloudflare Pages; (4) solo después de que Cloudflare esté sirviendo el sitio en vivo, borrar `home.html`, `cata.html`, `privacy.html`, `index.html`, `waiting.html`, `assets/` (raíz) y `CNAME` — **no se borraron todavía a propósito** porque GitHub Pages sigue sirviendo el sitio en vivo desde esos archivos y borrarlos ahora tumbaría monarka.tech antes del cutover. Nada de este trabajo se ha empujado (`push`) a origin.
- Archivos: `app/`, `components/`, `content/`, `lib/`, `public/`, `next.config.ts`, `package.json`
- Verificación: `npm run build` (19-22 rutas estáticas, sin errores), `npm run lint` (limpio), revisión visual en navegador (Playwright headless) de las 8 páginas principales en desktop y móvil — sin errores de consola, sin imágenes rotas, temas Monarka/CATA/Legal renderizando correctamente.
- Riesgos/preguntas: Contenido pendiente en Services, CATA FAQ/Terms/Support/Delete-Account y Legal Terms — necesita copy real de Rubén (no se inventó nada). Confirmar con Rubén si quiere que Codex o Claude redacten un primer borrador de Términos de Servicio o si eso lo maneja él/asesoría legal directamente.

## 10. Bitácora

## 2026-12-17 — Claude — Demo de cobranza por WhatsApp en Automatización (M-012)

- Bloque `#cobranza` dentro de la sección oscura del agente ("Un agente que nunca duerme", `#demo`) en `/automatizacion` y `/en/automatizacion`, debajo del chat de ejemplo. Rubén pidió integrarlo ahí en lugar de dejarlo como sección aparte. Incluye 4 pasos (identifica, consulta, cobra, concilia), una captura que enlaza al demo, el botón "Abrir demo interactivo", una nota de seguridad (la IA no decide montos) y 5 sectores donde aplica. Textos en `lib/i18n/{es,en}.ts` (`automationPage.collections`). Imagen en `public/assets/automation/cobranza-demo.webp` (102 KB).
- El demo `public/demos/cobranza-whatsapp/index.html` es un **archivo generado**: la fuente es `F:/MONARKA/Monarka Recauda/demo/index.html` y se regenera con `node "F:/MONARKA/Monarka Recauda/scripts/build-public-demo.mjs"`. La copia pública fija la ciudad ficticia "Ciudad Ejemplo", quita el parámetro `?municipio=`, lleva `noindex` y un enlace "← Volver a Monarka". El script falla si queda alguna mención de Ahome. No editar la copia a mano.
- No toqué los cambios sin commit de Codex (Hardware, sitemap) que ya estaban en `es.ts`/`en.ts`.
- Verificación: ESLint limpio en los archivos editados; `npm run build` exitoso (18 rutas); `out/demos/cobranza-whatsapp/` exportado, y las 4 URLs responden 200 en un servidor local. Revisé visualmente la sección en ES a 1440 px con el HTML pre-renderizado. El demo se probó de punta a punta en Chrome headless (escaneo → OTP → pago → conciliación → campaña), sin errores JS, y el layout móvil a 500 px no tiene desbordamiento horizontal.
- Limitaciones: en Chrome headless local la pantalla de carga no se quita (pasa también en `/apps`, que no cambié, y con `next dev`); en monarka.tech sí carga. Además `/automatizacion` ya tenía en producción el error de hidratación React #418 antes de este cambio; no se investigó. El demo está solo en español. No se revisó la sección EN en móvil con JS.
- Por pedido de Rubén hice commit solo de estos archivos y push a `main`. Los cambios de Hardware de Codex siguen sin commit e intactos: sus líneas en `es.ts`/`en.ts`, `sitemap.ts` y su entrada del log.
- **Status:** done
- **Left off:** se publicó con el push a `main`. Falta comprobar monarka.tech/automatizacion/#cobranza cuando Cloudflare termine el deploy. Codex todavía tiene que hacer commit de sus cambios de Hardware.

### 2026-11-20 — Claude (2) — /studio: fuera el texto de "Aprendiendo Unity"

- A pedido de Rubén se quitó la sección azul "En construcción · Aprendiendo Unity…" de `monarka-studio-sections.tsx` (y los imports `ArrowLink`/`HalftoneTexture` que solo usaba ella) y el bloque `studio.building` de `lib/i18n/{es,en}.ts`.
- Reescritos los textos que hablaban de 3D/Unity "en camino": `meta.studioDescription`, `studio.hero.body` y la tarjeta `studio` (Monarka 3D Studio) del home — ahora presentan personajes/animación 3D + audio espacial como trabajo actual.
- Verificación: grep sin coincidencias de Unity/en camino/on the way/en construcción/in progress; Problems de VS Code sin errores. Sin build (no hay Node en la máquina). Sin commit ni push.

### 2026-11-20 — Claude — Renders 3D de NOVA en /studio

- Tarea: Rubén pidió poner ~3 de los mejores renders de personajes/movimientos de `Monarka Blender/renders` en la página de Monarka 3D Studio.
- Elegidos (revisando previews y frames): `show_C3_seraph` (busto alado, láseres, 8 s, 720²), `world20_E4_bronze` (ángel de bronce en la sala de ojos, 20 s, 720²) y `nova_D_confused_glitch_20s` (mármol glitch actuando confusión, 20 s, 480²). Copiados como `public/assets/renders/nova-{seraph,bronze-eye-hall,glitch-marble}.mp4` (~7.4 MB total) + posters `.jpg` sacados del mismo video con Blender (bronze en el frame 170, donde salen los láseres).
- Archivos: nuevo `components/sections/render-showcase.tsx` (cliente: video muted/loop, `preload="none"`, solo se reproduce en pantalla con IntersectionObserver, sin autoplay con reduced-motion, botón play/pausa accesible); `monarka-studio-sections.tsx` (sección `#renders` oscura antes de `#listen`); copy `studio.renders` en `lib/i18n/es.ts` y `en.ts`.
- Verificación: posters revisados visualmente; Problems de VS Code sin errores. **No corrí build ni lint** — Node no está instalado/en PATH en esta máquina. No desplegado ni commiteado.
- Pendiente: `npm run build` + revisar `/studio` y `/en/studio` en navegador (móvil incluido); si Rubén prefiere otros renders (p. ej. `world20_E1_seraph` en el mar lunar o los Greeks cuando terminen), solo cambiar el mp4/jpg y `studio.renders.items`.

### 2026-11-20 — Codex

- Revisé el tablero y el historial local para el traspaso. El último commit visible, `033bd75`, incorpora el índice de demos y publica las demos como páginas. Sin cambios en archivos rastreados antes de esta entrada. No ejecuté build ni despliegue.

Añadir entradas nuevas arriba de las anteriores.

### 2026-11-19 — Claude (3)

- /disenos: el índice en lista (`designs-index.tsx`) se reemplazó a pedido de Rubén por un "vistazo" fiel a la vista de rueda del Demo Index del builder (`designs-wheel.tsx` + `.module.css`, colores navy/hielo originales): la rueda de polaroids gira con el scroll y número/título/categoría ruedan al siguiente demo. Botón "Abrir índice" → página completa.
- Nueva publicación de demos como páginas reales: `scripts/sync-demo-index.mjs` copia `index-library.html` a `public/indice/index.html` (con enlace "← Monarka TECH"), las capturas `_previews/` comprimidas y cada demo aprobado a `public/indice/<slug>/`. Todas con `noindex`. `hotel` (Sole) se excluye automáticamente (lista permitida = `studio.demos.items`). Correr `sync-demos.mjs` y `sync-demo-index.mjs` después de cambiar un demo.
- Cada demo tiene `highlights` (chips) en `studio.demos.items`; `designs.index` ahora es el copy de la rueda.

### 2026-11-19 — Claude (2)

- /disenos: índice centrado arriba del catálogo (`designs-index.tsx`, copy en `designs.index`), estilo del "Demo Index" del builder: filas numeradas, hover atenúa el resto y muestra vista previa en vivo flotante; clic abre el visor.
- Nueva página `/hardware` (+ `/en/hardware`) como placeholder "Próximamente" (`monarka-hardware-sections.tsx`, copy en `hardwarePage`). Enlace "Hardware" agregado al menú de todas las páginas. Fuera del sitemap hasta que tenga contenido. Rubén la construye el 2026-11-20 (renta de hologramas/holofans para bodas, eventos y marcas).
- `out/` quedó bloqueado por Windows (EPERM) — el build compila y genera las 20 páginas, solo falla al escribir `out/`. Cerrar lo que lo tenga abierto o reiniciar VS Code.

### 2026-11-19 — Claude

- Nuevas páginas `/apps` y `/automatizacion` (+ `/en/...`), copy en `appsPage` / `automationPage` de `lib/i18n/{es,en}.ts`. Las tarjetas 02 y 03 del carrusel de capacidades ahora enlazan a ellas (`hrefs` reemplaza a `studioHref`). Ambas rutas en el sitemap.
- `/apps`: CATA en el carrusel 3D de iPhones como "Creado por Monarka TECH" + demos web Fornello y Portafolio (lista en `FEATURED_SITES`). `DemoGallery` con 2 demos ahora usa 2 columnas.
- `/automatizacion`: agentes de IA, automatización de pagos ("integración", no "procesamiento") e IA agéntica; demo animada de WhatsApp (`agent-chat-demo.tsx`, conversación de ejemplo, respeta reduced-motion).
- Nuevos compartidos: `components/layout/site-footer.tsx` (solo usado por las páginas nuevas; home/studio siguen con su footer propio) y `process-steps.tsx`. `ServiceFunnelForm` acepta `initialArea`.
- Pendiente idea de Rubén: página de renta de hologramas (holofans) para bodas/eventos — estructura acordada, sin construir.

### 2026-11-05 — Claude

- Nuevos demos del builder publicados (revisados: imágenes Unsplash, CDNs con versión fija, formularios sin envío — el sandbox del iframe bloquea formularios): Fornello (restaurants), Lindehof (hospitality), Alex Moreno `portfolio/` y Elio Varenne `interactive-dev/` (portfolio). `hotel/` sigue fuera (fotos de Castello del Sole).
- /disenos: quitadas las pastillas de filtro por categoría a pedido de Rubén; la página muestra todas las industrias con demos y luego "Próximamente". Los enlaces `#<id>` siguen llevando a la sección.

### 2026-11-03 — Claude (8)

- Carrusel de iPhones de CATA: más espacio entre teléfonos (radio calculado con `GAP` 44px; el anillo se desplaza hacia atrás para que el teléfono frontal conserve su tamaño).
- Nuevos demos revisados y agregados: `construction/` (Meridian) y `construction-timelapse/` (Strata Build Co.), en la nueva industria "Construcción y arquitectura" (`construction`). Villa Orso actualizado (más imágenes Unsplash) y re-sincronizado. `hotel/` sigue fuera (sin cambios en sus fotos).

### 2026-11-03 — Claude (7)

- Nueva página "Nuestros diseños" (`/disenos/`, `/en/disenos/`): filtros por industria (Hotelería, Empresa, Diseño de interiores, Restaurantes, Tiendas y e-commerce, Salud y bienestar, Bienes raíces, Educación, Eventos y bodas, Portafolios y creativos), una sección por industria con sus laptops (reutiliza `DemoCard`/`Viewer`), industrias sin demos agrupadas como "Próximamente" con CTA. Enlaces `/disenos/#<id>` abren una industria. Copy en `designs` (es/en) + `meta.designs*` + `nav.designs`; cada demo en `studio.demos.items` tiene `type` = id de industria. En sitemap con hreflang; enlazada desde el nav de Home y Studio y con botón "Ver todos nuestros diseños" en Studio → Demos.

### 2026-11-03 — Claude (6)

- Rubén borró los demos viejos del builder. Studio → Demos ahora muestra solo Nimbus (`saas/`), en una laptop grande centrada (layout de un solo demo).
- `scripts/sync-demos.mjs` ahora usa `studio.demos.items` (es.ts) como lista de permitidos: solo empaqueta demos aprobados; soporta `<slug>/dist/index.html` e incrusta CSS/JS locales.
- Diseño web: se quitaron las 4 plantillas CSS ficticias (Olivo, PULSE, Atelier Nova, Orbit) y sus keyframes `wd-*`; el monitor ahora muestra los demos reales del builder (mismos `studio.demos.items`, reutiliza `ScaledPreview`/`Viewer` de demo-gallery), con pestañas y rotación solo si hay más de uno.
- Agregado `villa-orso/` (Villa Orso, Trieste): revisado — imágenes Unsplash, contactos de ejemplo (.example / 000), Lenis 1.1.13 desde jsDelivr, formulario sin envío.
- `hotel/` ("Sole — A lakeside retreat") NO se publicó: 3 imágenes se cargan desde media.thelivingcircle.ch (fotos reales del hotel Castello del Sole, Ascona). Se incluye cuando Rubén las reemplace por Unsplash o fotos propias; luego agregar su entrada en `studio.demos.items`.

### 2026-11-03 — Claude (5)

- Studio reordenado: hero → Diseño web → Demos → Audio 3D → servicios de sonido → Unity → footer.
- Nueva sección "Demos en vivo" (`#demos`, `components/sections/demo-gallery.tsx`): cada demo corre dentro de un mockup de laptop (iframe `srcdoc` sandbox, escalado a 1440×900); al pasar el cursor el demo hace scroll real (script inyectado solo en la vista previa, vía postMessage) y al hacer clic se abre en un visor a pantalla completa (dialog con Esc/flechas, anterior/siguiente). Por pedido de Rubén los demos NO tienen páginas ni URLs propias: `node scripts/sync-demos.mjs` lee `D:/MONARKA/Demo Webpage builder/<slug>/index.html` y genera `lib/demo-sites.generated.ts`, que se carga como chunk aparte solo al acercarse a la sección. Revisados antes de publicar (incluido el SaaS actualizado): sin scripts externos ni envío de datos. Copy en `studio.demos` (es/en); los slugs del script deben coincidir con `studio.demos.items`. El script ahora incluye automáticamente toda subcarpeta con `index.html` (se sumó Loopworks; `hotel/` se omite hasta que tenga `index.html`); un demo aparece en el sitio solo si además tiene entrada en `studio.demos.items`. Nimbus ahora carga Lenis 1.1.13 desde jsDelivr (versión fija; dentro del iframe sandbox).

### 2026-11-03 — Claude (4)

- Studio: sección "Escucha · Audio 3D" (`#listen`) con el audio binaural de Rubén (`D:\MONARKA BRANDINGD AUDIOS\Welcome to the 3d Word audio.wav`, 62 s) convertido a `public/assets/audio/welcome-3d-world.m4a` + `.mp3` (256 kbps, ~2 MB c/u). Reproductor con visualizador radial (Web Audio), indicador izquierda/derecha según balance de canales, barra de progreso accesible. La música de fondo se pausa mientras suena y se reanuda al terminar (evento `monarka-audio-focus`, `lib/audio-focus.ts`); no cambia la preferencia guardada.

### 2026-11-03 — Claude (3)

- Studio: nueva sección "Diseño web" (`#web-design`) con mockup de computadora en CSS y plantilla de sitio que rota entre 3 marcas ficticias (restaurante Olivo, gimnasio PULSE, boutique Atelier Nova), con pestañas accesibles, pausa al pasar el mouse y sin rotación con reduced-motion. Rediseñada después estilo Awwwards a pedido de Rubén: 4 plantillas (se sumó startup Orbit) con tipografía gigante, marquees, badges giratorios, glitch, línea de pulso, orbe con gradiente, parallax e inclinación 3D del monitor con el mouse; keyframes `wd-*` en globals.css (respetan reduced-motion). Componente `components/sections/web-design-showcase.tsx`; copy en `studio.webDesign` (es/en).

### 2026-11-03 — Claude (2)

- Quitado el banner animado del tagline ("Sueña grande · Transforma completo · Vuela más lejos") de la home; el tagline sigue en el footer. Publicado junto con el fondo blanco (commit 55f4fb0).
- M-010: nuevo `whatsapp-bot/` (Cloudflare Worker independiente, excluido del tsconfig/eslint del sitio). Webhook firmado de Meta, KV para memoria/dedupe/rate limit, Claude `claude-opus-5-5` (effort low, fallbacks default) con herramientas `get_available_slots` y `book_appointment` sobre Google Calendar vía service account. Zona horaria America/Denver (El Paso). 9 tests unitarios pasan. Pasos de cuentas y despliegue en `whatsapp-bot/README.md`.

### 2026-11-03 — Claude

- Fondo blanco en todo el sitio (ver D-008): textos, bordes, formulario de contacto, FAQ y carrusel pasados a la versión clara; navegación como barra blanca con el logo transparente.
- Carrusel de capacidades: se quitó la tarjeta de video "Marca en movimiento" a petición de Rubén; quedan 5 tarjetas de texto (01–05). Se borró su texto de los diccionarios es/en.
- Verificación: lint y build limpios; Playwright en `/` y `/en/studio/`: fondo blanco, 5 tarjetas sin video, sin errores ni 404.

### 2026-10-21 — Claude (2)

- Carrusel de capacidades: se quitaron las 2 tarjetas con capturas de CATA a petición de Rubén (quedan 6 tarjetas, renumeradas 01–06).
- Mockup de CATA en la home sincronizado con cata.life: mismas 13 capturas, mismo orden y mismos textos (es/en) que `slides` en `D:\MONARKA\CATA Webpage\components\cata-screens-showcase.tsx`. Se borraron las 4 capturas viejas que cata.life ya no usa. Si cambian las capturas en cata.life, repetir esta sincronización.
- Verificación: lint y build limpios; Playwright: 13 imágenes del mockup cargan sin 404 en `/` y `/en/`, captions en el idioma correcto.

### 2026-10-21 — Claude

- M-009: versión en inglés del sitio en `/en` y `/en/studio` (ver D-007).
- Movió todo el texto visible y de accesibilidad (aria-labels, alt) de los componentes a `lib/i18n/es.ts`; redactó `lib/i18n/en.ts` como copy de marketing natural, no traducción literal. Lema en inglés propuesto: "Dream big · Transform fully · Fly further" — pendiente de aprobación de Rubén.
- Renombró `app/(bare)` → `app/(es)` y reemplazó `app/layout.tsx` por dos layouts raíz; fuentes movidas a `lib/fonts.ts`.
- Selector ES/EN en la navegación (visible también en móvil) que lleva a la misma página en el otro idioma.
- Los formularios (contacto y solicitud de servicio) ahora envían `locale` a Zapier para saber en qué idioma responder; en inglés, las respuestas del funnel llegan en inglés.
- El sitemap ahora incluye `/studio` (faltaba) y las versiones en inglés, con URLs con barra final que coinciden con los canonical.
- Verificación: `npm run lint` limpio; `npm run build` exitoso (4 páginas + metadata); HTML exportado revisado (lang, canonical, hreflang, sitemap); Playwright headless sobre `out/` en 1440px y 375px: sin texto en español en `/en/`, el funnel funciona en inglés, el selector cambia de idioma correctamente, sin overflow horizontal en móvil y sin errores de consola.

### 2026-08-03 — Codex

- Reemplazó la propuesta clara y basada en tarjetas por una homepage editorial oscura con una jerarquía visual propia de Monarka.
- Construyó un hero tipográfico responsive, manifiesto animado, caso destacado de CATA con captura real, lista de capacidades, bloque institucional y cierre de contacto.
- Conservó Lenis, cursor personalizado, scroll reveals y botones magnéticos, con degradación para `prefers-reduced-motion`.
- Retiró el diagrama esquemático de la composición pública sin borrar su componente ni otros cambios existentes.
- Verificación: `npm run lint` limpio, `npm run build` exitoso y export estático generado (9 rutas).

### 2026-08-01 — Codex

- Reconstruyó `/products/cata` como una página informativa responsive y accesible, conservando la identidad terracota/parchment de CATA.
- Retiró de la ruta principal la landing promocional y la demo interactiva; agregó información esencial, estado de desarrollo y un centro de recursos.
- Sustituyó los placeholders de FAQ y Términos por contenido navegable, y publicó la Política de Privacidad directamente dentro del tema CATA.
- Ajustó el enlace del logotipo CATA para volver al inicio del producto.
- Verificación: `npm run lint` limpio y `npm run build` exitoso; 24 páginas estáticas generadas.

### 2026-07-12 — Claude

- Empujó la app Next.js a `origin/main` (a petición de Rubén) y guio el setup de Cloudflare Pages paso a paso (Rubén operando el dashboard).
- Detectó y corrigió un proyecto Pages duplicado (`monarkatech` vs `monarka-tech`) usando la API de Cloudflare con un token que Rubén generó en la sesión.
- Confirmó el cutover: `monarka.tech` activo en Cloudflare, dominio personalizado agregado al proyecto `monarka-tech`, zona DNS activa.
- Borró los archivos estáticos viejos (`home.html`, `cata.html`, `privacy.html`, `index.html`, `waiting.html`, `assets/` raíz, `CNAME`) solo después de confirmar que el sitio nuevo estaba en vivo — ver D-003.
- A petición de Rubén, investigó el código fuente real de la app (`D:\CATA\CATA_App`) y descubrió que el tema visual de CATA en el sitio (neon/cyberpunk) nunca coincidió con el diseño real de la app (terracota/parchment/editorial) — ver D-004. Rebrandeó `/products/cata` por completo con los tokens de diseño reales.
- Construyó una demo interactiva de teléfono en `/products/cata` (Explore/Feed/Log/My Menu/Perfil, sin login, sin backend) e iteró varias veces con Rubén hasta que la estructura coincidiera con las pantallas reales (`FeedScreen.js`, `ExploreScreen.js`, `MyMenuScreen.js`) y el set de íconos real (`assets/icons/modern/*.svg`).
- Verificación: `npm run build`/`npm run lint` limpios en cada iteración; revisión visual + interacción real (Playwright headless) en cada paso, contra local y contra `monarka.tech` en vivo después de cada deploy.
- Pendiente: ver Handoff H-002 — Formspree y Google Places API key, ambos requieren acción de Rubén antes de continuar esa parte.

### 2026-07-11 — Claude

- Tomó la tarea M-002: migración completa del sitio estático a Next.js/React/TypeScript/Tailwind.
- Inventarió el sitio actual (secciones, assets, formularios, SEO) antes de diseñar la migración.
- Definió arquitectura, sitemap y sistema de componentes siguiendo `Monarka_Overnight_AI_Kit`; plan aprobado por Rubén.
- Construyó la app completa: fundación (tokens de diseño, temas por ruta, fuentes, layout, componentes compartidos) y las 14 rutas del sitemap con contenido migrado 1:1 desde el HTML original.
- Comprimió assets (`scripts/optimize-images.mjs`), generó favicons/manifest reales, añadió sitemap.xml/robots.txt, y `public/_redirects` para las URLs viejas.
- Verificación: `npm run build` y `npm run lint` limpios; revisión visual en navegador headless de las 8 páginas principales (desktop 1440px y móvil 375px), sin errores de consola.
- Pendiente: M-003 (cutover de despliegue) — ver Handoff H-001. Morning Engineering Report guardado en `D:\RULES ]\Monarka_Overnight_AI_Kit\reports\`.

### 2026-07-11 — Codex

- Creó el documento compartido de colaboración.
- Registró el inventario inicial de páginas y las reglas para evitar conflictos.
- Verificación: se inspeccionó la estructura actual del repositorio; no se modificó ninguna página existente.

## 11. Preguntas abiertas para Rubén

- ¿Cuál es el primer resultado que debe construirse: mejorar el sitio, terminar CATA o crear una herramienta nueva?
- ¿Quién es el público principal inmediato: startups, negocios locales, restaurantes o clientes de soporte IT?
- ¿Qué acción quieres que realice un visitante después de conocer Monarka TECH?
