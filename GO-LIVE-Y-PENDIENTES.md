# Go-live (reemplazo del Wix) + ajustes pendientes

> Estado al 2 dic 2026: el sitio está muy avanzado (bilingue ES/EN, 57 proyectos,
> publicaciones, clientes, CarbonBox ampliado, redes reales, video en el hero).
> Esto es lo que falta para **reemplazar el Wix** y un par de ajustes de la revisión.

## 🚀 Go-live (para apagar el Wix y dejar este)

1. **Dominio:** conectar **kimsa.co** a Vercel (apuntar el DNS). Hoy vive en `kimsa-web-livid.vercel.app`.
2. **Redirecciones 301** de las URLs viejas de Wix a las nuevas (para no perder SEO). Ejemplos:
   - `/gestión-climática` → `/servicios/gestion-climatica`
   - `/psicología-ambiental` → `/servicios/psicologia-ambiental`
   - `/tecnologia-para-la-naturaleza` → `/servicios/carbonbox`
   - `/curso-de-psicología-ambiental` → `/curso-psicologia-ambiental`
   - `/about-6` → `/nosotros`
   - `/proyectos` → `/proyectos` (igual)
   (revisar el resto de rutas que tenga el Wix actual.)
3. **Formulario de contacto:** probar en producción que el envío llegue por el webhook de n8n al correo del equipo.
4. **SEO / analítica:** `sitemap.xml`, `robots.txt`, favicon, imágenes Open Graph (para compartir en redes) y Google Analytics / Search Console.
5. **Cambios locales sin subir:** en el equipo hay 3 archivos modificados sin commitear (`src/pages/index.astro`, `src/components/surfaces/ServiceCard.astro`, `src/pages/en/index.astro`). Commitear o descartar antes de publicar.

## 🎨 Ajustes de diseño pendientes (revisión del 2 dic)

- **(4)** Sello Cámara de Comercio ("Empresa del Año"): confirmar que quedó con **fondo transparente** y un poco **más grande**.
- **(11)** Gestión Climática — sección "Qué hacemos / Nuestra oferta": sigue con **fondo claro**; se había pedido probar **fondo oscuro** o algo más dinámico (las tarjetas ya tienen degradado).
- **(17)** Consistencia del tratamiento de tarjetas de color en todo el sitio (Nosotros, Nuestra historia, Donaciones/Ceiba, Dónde estamos).
- **(18)** Experimento de estilo CarbonBox (era solo prueba) — verificar si quedó en la rama `rediseno-home`.

## 🖌️ Pulido visual (fase posterior, NO urgente, NO bloquea el go-live)

El sitio es sólido pero tiende a "muchas tarjetas". Se probó una versión pasando una sección a **lista editorial plana** y **no convenció** (quedó "muy plana / sin gracia"). Conclusión: **no** ir por listas planas. Si se retoma el pulido, buscar una dirección con **más carácter** manteniendo la calidez de la marca (fotografía protagonista, algo de asimetría, un par de momentos tipográficos) — sin sobrecargar. Dejar para más adelante.
