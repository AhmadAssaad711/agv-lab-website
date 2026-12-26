# AGV lab website

Website-only repository. Research development, internal material, datasets and model weights remain separate.

## Structure

```text
docs/
  _config.yml
  _data/
    lab.yml
    publications.json
    projects.json
    people.json
    fyps.json
  assets/
    images/
    css/
```

## Fill in the content

- [Lab information](docs/_data/lab.yml): name, introductory description, affiliation and contact.
- [Publications](docs/_data/publications.json): verified published work/preprints; add public, approved records with exact titles and confirmed publication status.
- [Research projects](docs/_data/projects.json): records with `id`, `title`, `topic`, `summary`, `status`, `authors`, `project_url`, `code_url`, `image`.
- [People](docs/_data/people.json): records with `name`, `role`, `affiliation`, `profile_url`, `image`.
- [FYPs](docs/_data/fyps.json): records with `academic_year`, `title`, `team`, `summary`, `code_url`, `report_url` (only public, approved links).
- `docs/assets/`: approved website media and styles.

Only include venues for accepted/published papers. Incomplete or unapproved submissions must stay out of the public repository until cleared for disclosure; never commit private manuscripts, restricted datasets, or private links.

This is a minimal navigable scaffold with no finalized visual design or unverified project content. The static Jekyll pages consume the data files above. Use GitHub Pages with the main branch and /docs as publishing source. Expected URL: https://ahmadassaad711.github.io/agv-lab-website/.
