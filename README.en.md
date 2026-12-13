# 🔎 inemaSEO — your site in the spotlight

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![inemaSEO — your site in the spotlight](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-seo-metodo/guia/en/)

The method we use across the ARCKHÉ AI ecosystem to get found on **Google**, **Bing** and in answers from
**AIs** (ChatGPT, Perplexity, Copilot, AI Overviews), with no paid tools and no invented content.
AI agents do the repetitive work; the human decides.

## 📖 User guide

Full guide (landing page + step by step): **https://linnoff88-dev.github.io/arckhe-seo-metodo/guia/en/**

🎬 Video: https://www.youtube.com/watch?v=RIJ3lUGQJL8

## The 10 steps

1. **Real audit:** the HTML the server delivers (canonical, hreflang, JSON-LD, internal links).
2. **Technical foundation:** a single canonical, sitemaps with language, robots letting the AIs in, `llms.txt`, content manifest, `noindex` on thin pages.
3. **Brand-free measurement:** weekly Search Console export separating searches for your own name.
4. **Entity:** `Person` + `Organization` with a fixed `@id` on every page and subdomain.
5. **One territory per site:** evergreen, news and events in different places; one owner page per intent.
6. **Original content:** pillars, question pages with a direct answer, fact sheets with extracted and validated data.
7. **Hubs and internal links:** a ladder of links, hub pages that read the other sites' manifests.
8. **Backlinks:** each satellite links to the right page on the main site.
9. **News with its own page:** `NewsArticle`, permanent archive, minimal body with facts from the source only.
10. **Notify and follow up:** IndexNow + Bing on every publish, weekly review, monthly test on the AIs.

Details, keyword score and plan B: [docs/METODO.md](docs/METODO.md) (in Portuguese) ·
publishing checklist: [docs/CHECKLIST.md](docs/CHECKLIST.md) (in Portuguese).

## Tools

| File | What it does |
|---|---|
| `tools/auditoria.sh` | technical SEO X-ray of a site (read-only) |
| `tools/gsc_semanal.py` | weekly Search Console export separating the brand |
| `tools/gsc_inspecionar.py` | indexing status of each URL (URL Inspection API) |
| `tools/avisar_buscadores.sh` | IndexNow + Bing Webmaster, only with URLs that return 200 |
| `tools/link_de_volta.py` | backlinks from satellites to the main site, in batch, with dry run |
| `tools/validar_extracao.mjs` | anti-invention lock for LLM-generated text |
| `templates/` | `robots.txt`, `llms.txt`, `content-index.json`, entity and news JSON-LD, prompts |

Nothing here contains a key, ID or site data: everything comes in through environment variables or arguments.

## Related projects

- [WebMCP Readiness](https://webmcp.arckhe.pro/): test whether your site is ready for AI agents.
- [WebMCP Training](https://linnoff88-dev.github.io/arckhe-seo-metodo/webmcp-1-formacao/): five courses, from zero to expert.
- [AIV 2026 — AI Visibility](https://linnoff88-dev.github.io/arckhe-seo-metodo/guia/): AEO/GEO playbook.
- [WebMCP at ARCKHÉ AI Events](https://eventos.arckhe.pro/webmcp/)
- [claude-seo](https://github.com/linnoff88-dev/claude-seo): SEO analysis skill for Claude Code.
- [Learn AI at ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-seo-metodo/aprender-inteligencia-artificial/)

---

MIT License · [ARCKHÉ AI](https://arckhe)
