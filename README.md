# eliesaikali.github.io

Site personnel d'Élie Saikali. Thème [al-folio](https://github.com/alshedivat/al-folio) (licence MIT, voir `LICENSE`),
bilingue avec [jekyll-polyglot](https://github.com/untra/polyglot) : français sur `/`, anglais sur `/en/`.

## Ce qui diffère du modèle al-folio

| Fichier | Changement |
|---|---|
| `Gemfile` | ajout de `jekyll-polyglot` |
| `Gemfile.lock` | supprimé : il est régénéré par GitHub Actions avec polyglot |
| `_config.yml` | identité, `url`, `baseurl` vide, jekyll-scholar (`Saikali`), bloc polyglot à la fin |
| `_data/socials.yml` | courriel, Scholar, ORCID, HAL, ResearchGate, GitHub, LinkedIn |
| `_pages/about.md`, `_pages/about-en.md` | accueil FR et EN (même `permalink`, `lang` différent) |
| `_pages/publications.md`, `_pages/publications-en.md` | publications FR et EN, une seule source `.bib` |
| `_bibliography/papers.bib` | travaux personnels, repris du `.bib` du manuscrit d'HDR |
| `_includes/header.liquid` | copie de l'en-tête d'`al_folio_core` + bouton FR/EN |
| `assets/img/prof_pic.jpg` | photo |
| `_pages/research*.md`, `_projects/*.md` | page Recherche : socle HPC + 3 axes, publications associées par axe (champ `axis` du `.bib`) |
| `_pages/team*.md`, `software*.md`, `teaching*.md`, `cv*.md` | équipe, logiciels, enseignement, CV |
| `_news/*.md` | actualités (une version FR et une EN, même `permalink`) |
| `_pages/redirect-*.md` | anciennes adresses `/publi/` et `/links/` redirigées |
| `assets/css/main.scss` | copie de la feuille d'`al_folio_core` + réglages (couleur, photo, adresse) |
| exemples supprimés | `_posts`, `_news`, `_projects`, `_teachings`, `_books`, pages de démonstration, workflows autres que `deploy.yml` |

## Ajouter une page

Créer deux fichiers dans `_pages/` avec le même `permalink` :
`lang: fr` dans l'un, `lang: en` dans l'autre.
Les images, PDF et vidéos vont dans `assets/` : ils sont communs aux deux langues.

## Tester en local (facultatif)

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000 et http://localhost:4000/en/
```
