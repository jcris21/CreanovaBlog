# CreaNovas Blog

Blog en español del programa [CreaNovas](https://creanovas.cc), construido con [Hugo](https://gohugo.io) y publicado gratis en GitHub Pages mediante GitHub Actions.

## Por qué este stack (costo: $0)

- **Hugo** es un generador de sitios estáticos, open source y gratuito.
- **GitHub Pages** es gratis para repositorios públicos.
- **GitHub Actions** con runners estándar es gratis e ilimitado para repositorios públicos (sin límite de minutos/mes). Esto es lo que confirma la documentación oficial de GitHub sobre precios de Actions y Pages.
- El único costo real es el dominio (`creanovas.cc`, ya existente) y, opcionalmente, tiempo de mantenimiento.

A diferencia de `CreanovasLP` (el sitio principal, servido vía Cloudflare Workers), este blog es un sitio Hugo independiente pensado para publicar contenido SEO/AEO con alta frecuencia sin tocar el landing page.

## Cómo publicar un artículo nuevo

1. Crea una carpeta en `content/posts/tu-slug-del-articulo/` con un archivo `index.md` (o usa `hugo new posts/tu-slug/index.md`, que parte del archetype en `archetypes/posts.md`).
2. Completa el front matter: `title`, `date`, `description`, `summary` (el TL;DR que aparece arriba del artículo), `tags`, `categories`, y opcionalmente `faq` (lista de preguntas/respuestas — se marca automáticamente como `FAQPage` para motores de respuesta tipo ChatGPT/Perplexity).
3. Escribe el cuerpo en Markdown. **Regla de AEO: el primer párrafo debe responder la pregunta del título directamente**, antes de dar contexto.
4. Haz commit y push a `main`. GitHub Actions construye y despliega automáticamente (toma 1-2 minutos).

Para previsualizar en local antes de publicar: instala Hugo extended (`v0.168.0` o superior) y corre `hugo server -D` desde la raíz del repo.

## SEO y AEO (Answer Engine Optimization)

Cada página incluye automáticamente:

| Función | Dónde |
|---|---|
| Meta description, canonical, Open Graph, Twitter Card | `layouts/partials/seo-head.html` |
| JSON-LD `Article` + `FAQPage` (schema.org) | `layouts/partials/seo-head.html` |
| Sitemap XML | generado automáticamente por Hugo |
| `robots.txt` con permisos explícitos para crawlers de IA (GPTBot, ClaudeBot, PerplexityBot, Google-Extended, etc.) | `layouts/robots.txt` |
| `llms.txt` (resumen del sitio para asistentes de IA) | `static/llms.txt` |
| Feed RSS | automático (`/index.xml`) |

## Dominio personalizado

El archivo `static/CNAME` ya apunta a `blog.creanovas.cc`. Para activarlo:

1. En el proveedor DNS de `creanovas.cc`, crea un registro **CNAME**: `blog` → `jcris21.github.io` (o un registro `A`/`ALIAS` apuntando a las IPs de GitHub Pages si tu proveedor no soporta CNAME en subdominios).
2. En GitHub: **Settings → Pages**, confirma que el "Custom domain" muestra `blog.creanovas.cc` y activa **"Enforce HTTPS"** una vez que el certificado esté listo (puede tardar unos minutos tras propagar el DNS).

> Si el dominio final no es `creanovas.cc`, actualiza `static/CNAME` y el `baseURL` en `hugo.toml` antes de publicar.

## Notas técnicas

- Hugo está pineado a `v0.168.0` tanto en el workflow de Actions como recomendado en local, para evitar sorpresas de compatibilidad.
- Este sitio es **de un solo idioma (español)** — a diferencia del blog de AI Leverest Academy, no usa la configuración multilingüe de Hugo (`[languages]`), por lo que no aplica la regla de `contentDir` explícito que sí es necesaria en sitios bilingües.
- Las imágenes Open Graph por defecto están en `static/images/og-default.png`. Cada artículo puede definir su propia imagen en el front matter (`images: ["/images/mi-imagen.png"]`).
