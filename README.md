# ¿Es real esta llamada o anuncio? · Is this call or ad real? (Arizona)

A free, ad-free, zero-tracking, Spanish-first page (Spanish and English). Two jobs: spot fake addiction treatment helplines, and handle a caller who demands bond money after an arrest. Official numbers only, linked and dated. No build step: plain HTML, CSS and one small JS file.

Status: private draft. Planned address once shipped: https://brianallengit.github.io/es-real-esta-llamada-az/

Facts and how each was checked: [docs/SOURCES.md](docs/SOURCES.md). Spanish that needs a native read: [docs/NEEDS-NATIVE-READ.md](docs/NEEDS-NATIVE-READ.md). Check results: [docs/DEFINITION-OF-DONE.md](docs/DEFINITION-OF-DONE.md).

Privacy: no cookies, no storage, no analytics, no ads, no outside scripts or fonts; a strict Content Security Policy blocks outside requests. Language lives only in the address (`?lang=en`).

Audit: `tools/audit.js` runs in the Playwright Docker image (axe, overflow, screenshots, icons, og image). No dependencies are added to the repo.

License: MIT, see `LICENSE`.
