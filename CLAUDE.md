# gvcnet-site

## What this project is
Sitio web para gvcnet.mx: marca propia de Javier, separada de gvcweb.mx, enfocada exclusivamente en servicios de inteligencia artificial (consultoría, automatización, agentes de IA, etc.). Dirigido a empresas/clientes que buscan específicamente soluciones de IA, no el catálogo completo de GVCWEB. Se revisa el contenido de cerebrocreations.com (sitio del hermano de Javier, con quien colabora) como referencia de estilo/contenido, pero el alcance de gvcnet.mx se limita solo a los servicios de IA.

## Which line of work
**Negocio propio** (confirmado por Javier el 2026-12-02). Nunca mezclar con otros proyectos (gvcweb-site, clientes, etc.).

## Stack & architecture
Sitio estático (HTML/CSS/JS), sin build ni framework — mismo enfoque que gvcweb-site (evita bugs de hydration de Next.js). Node.js LTS instalado: v24.18.1 (solo se usaría para un servidor local de desarrollo si se necesita, no hay build).

## Conventions
- Global rules in `~/.claude/CLAUDE.md` always apply.
- Deliverable texts verbatim in `assets/`, dated; old versions in `assets/archive/`.
- Secrets only in `.env` (every `.env*` gitignored; `.env.template` holds placeholders only).

## How to run
El sitio vive en `docs/` (así lo requiere GitHub Pages para servir desde una subcarpeta). Abrir `docs/index.html` directamente, o para desarrollo local: `cd docs && python3 -m http.server 8744` y abrir `http://localhost:8744`.

## Publicación
Publicado con GitHub Pages desde el repo `jcansecov/gvcnet-site` (repo público — ver Decisions log en PROJECT_STATE.md), rama `main`, carpeta `/docs`. Dominio personalizado vía `docs/CNAME` (`gvcnet.mx`) + registros DNS apuntando a GitHub Pages.

## Do NOT
- No mezclar contenido/servicios que no sean de IA (ese catálogo pertenece a gvcweb.mx, no a gvcnet.mx).
- No copiar texto o diseño de cerebrocreations.com tal cual — es referencia, no fuente a reproducir sin revisión (derechos del hermano/Cerebro Creations).

Project status lives in PROJECT_STATE.md — read it first, update it during work.

@PROJECT_STATE.md
