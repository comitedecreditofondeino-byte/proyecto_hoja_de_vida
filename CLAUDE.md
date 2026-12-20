# Instrucciones del proyecto — Concurso Docente 2026

## Deploy

El sitio en vivo **www.pabloramirezmeneses.com** se sirve desde Vercel conectado a:

**GitHub repo del deploy**: `https://github.com/comitedecreditofondeino-byte/proyecto_hoja_de_vida`
**Remote local**: `fondeino`

Para deployar cualquier cambio:
```
git push fondeino main
```

- El remote `origin` (`Pablo-app-developer/proyecto_hoja_de_vida`) es solo espejo — NO dispara Vercel.
- Si `fondeino` no está configurado como remote: `git remote add fondeino https://github.com/comitedecreditofondeino-byte/proyecto_hoja_de_vida.git`
- Vercel dashboard: https://vercel.com/fondeino/proyecto-hoja-de-vida

## Verificación de deploy

`curl` está bloqueado por Vercel Security Checkpoint — no funciona para verificar el sitio en vivo. Verificar manualmente en el browser o usar la Vercel API.

## Arquitectura del repo

- `/concurso_docente/index.html` — portal principal (~260KB+)
- `/BANCO_PREGUNTAS/` — bancos JSON de preguntas
- `/concurso_docente/BANCO_PREGUNTAS/` — mirror (siempre mantener sincronizado)
- `/sw.js` — Service Worker PWA (versión actual: cd26-v2.3.0)
- `/api/` — endpoints serverless Vercel (Claude Sonnet 4.6)
