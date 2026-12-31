# adamu.tech

Personal site for **Adamu Abubakar**, a computational linguist and scholar of French and Francophone studies who earned a Ph.D. in Romance Languages from the University of Alabama in December 2026. Research includes Hausa speech AI and digital humanities.

**Live:** [https://adamu.tech](https://adamu.tech)

This repository is a Next.js app (not a static HTML GitHub Pages tree). Production deploys from `main`.

## Routes

| Path | Page |
|------|------|
| `/` | Home (Murya, projects, contact) |
| `/cv` | CV |
| `/projects` | Projects |
| `/about` `/academic-cv` `/curriculum-vitae` `/skills` | Old URLs; redirect to `/cv` |
| `/contact` | Contact form |
| `/blog` | Blog; posts are Markdown files in `content/blog/` (how to publish: [docs/BLOG.md](docs/BLOG.md)); RSS at `/feed.xml` |
| `/papers/agentic-ai` | Working paper |
| `/admin` | Private tools; not linked from the site, `noindex` |
| `/mapping` | Mapping Voices — redirect (`public/mapping/index.html`) to the atlas deployed from [adab-tech/mapping](https://github.com/adab-tech/mapping); dataset DOI [10.5281/zenodo.22996478](https://doi.org/10.5281/zenodo.22996478) |

Related live systems: [app.murya.ng](https://app.murya.ng) · [globalopportunities.app](https://globalopportunities.app) · [imodoye.ng](https://imodoye.ng) · [Hugging Face](https://huggingface.co/adab-tech)

## Local development

The dev server and production build regenerate the CV downloads from
`content/site/cv.json`. Install LibreOffice Writer (`soffice` on PATH) and
`python-docx==1.2.0` in the Python 3 environment used by `npm`. Run
`npm run export:cv` to refresh the files while the dev server is running.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

```bash
npm run build
npm start
```

Contact-form email goes through a separate Cloudflare Worker (`cf-worker/`). See [cf-worker/README.md](cf-worker/README.md).

## Stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4

## License

The site source is public on GitHub for reference; all rights reserved — see [LICENSE](LICENSE). Datasets and models linked from the pages have their own licenses (see Hugging Face cards).
