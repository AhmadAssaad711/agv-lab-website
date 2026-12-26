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
  _layouts/
  _includes/
  research/
  publications/
  deployment/
  people/
  assets/
    images/
    css/
```

## Fill in the content

- [Lab information](docs/_data/lab.yml): name, introductory description, affiliation, contact and optional approved introductory image.
- [Publications](docs/_data/publications.json): verified published work/preprints; add public, approved records with exact titles and confirmed publication status.
- [Research projects](docs/_data/projects.json): records with `id`, `title`, `topic`, `summary`, `status`, `authors`, `project_url`, `code_url`, `image`.
- [People](docs/_data/people.json): records with `name`, `role`, `affiliation`, `profile_url`, `image`.
- [Deployment](docs/_data/fyps.json): engineering projects and prototypes, including approved FYPs; records with `academic_year`, `title`, `team`, `summary`, optional `status`, `code_url`, `report_url` (only public, approved links). Clarify maturity rather than calling every prototype a completed field deployment. The existing `/fyps/` address is retained for compatibility.
- `docs/assets/`: approved website media and styles.

Only include venues for accepted/published papers. Incomplete or unapproved submissions must stay out of the public repository until cleared for disclosure; never commit private manuscripts, restricted datasets, or private links.

This is a minimal academic website scaffold, styled with plain HTML and CSS, with no unverified project content. The static Jekyll pages consume the data files above. Use GitHub Pages with the main branch and /docs as publishing source. Expected URL: https://ahmadassaad711.github.io/agv-lab-website/.
