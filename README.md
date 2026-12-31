# agent-skills-seo

SEO, AI search (AEO/GEO), ASO, schema, site architecture, link building.

Kumpulan 8 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (8)

| Skill | Deskripsi |
|---|---|
| [ai-seo](skills/ai-seo/SKILL.md) | When the user wants to get cited and recommended in AI answers (ChatGPT, Perplexity, AI Overviews), or asks why AI cites a competitor, which content gets cited, or whether llms.txt or a page format is |
| [aso](skills/aso/SKILL.md) | When the user wants to audit or optimize an App Store or Google Play listing, or asks which title, keywords, or screenshots to pick or why downloads are low: subtitle, description, ratings, and compar |
| [directory-submissions](skills/directory-submissions/SKILL.md) | When the user wants to list a product in startup, SaaS, AI, MCP, and review directories, or asks which directories are worth it or whether listings are working: Product Hunt, G2, Capterra, Alternative |
| [link-building](skills/link-building/SKILL.md) | When the user wants backlinks and mentions that lift rankings and AI citations, or asks how to get sites to link, whether a link tactic is safe, or where to buy placements: link gaps, unlinked mention |
| [programmatic-seo](skills/programmatic-seo/SKILL.md) | When the user wants SEO pages at scale from templates and data, or asks whether a page set will rank or look thin: location, integration, comparison, directory, and '[X] for [Y]' pages, each useful ra |
| [schema](skills/schema/SKILL.md) | When the user wants to add, fix, or validate schema markup (JSON-LD), or asks which type fits a page or whether some markup is allowed: product, review, recipe, FAQ, rich result eligibility (FAQ no lo |
| [seo-audit](skills/seo-audit/SKILL.md) | When the user wants to audit or diagnose SEO, or asks why traffic dropped, a page won't rank, or whether a setup like canonicals, hreflang, or redirects is right: technical SEO, indexing, Google updat |
| [site-architecture](skills/site-architecture/SKILL.md) | When the user wants to plan or restructure a website, or asks which pages they need or where something belongs: hierarchy, navigation, URL structure, internal linking, website builders and migrations. |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
