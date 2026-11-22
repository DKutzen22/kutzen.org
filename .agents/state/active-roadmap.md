# Active Roadmap & Milestone Tracker

---

### Track 1: Content Expansion & Featured Projects
- [x] Author initial featured project deep-dive: Papertrail résumé-as-code (`projects/papertrail/index.qmd`)
- [ ] Add project deep-dive for **Phantom**: Snakemake phage genomics workflow
- [ ] Add project deep-dive for **anchor-op**: Perturb-seq single-cell benchmarking
- [ ] Add project deep-dive for Phage annotation visualization tools (R / Python)
- [ ] Author additional essays for *Reading Frames* blog (`blog/`)

---

### Track 2: Visual Polish, Interactive Features & Typography
- [x] Establish design system tokens and palette in `brand/_brand.yml`
- [x] Configure dual themes (`flatly` light / `darkly` dark) and custom code styling (`assets/custom.scss`)
- [x] Build custom poetry notebook layout and serif styling (`poem.qmd`)
- [ ] Embed interactive 3D structures via `jmbuhr/molstar` extension for phage/structural biology posts
- [ ] Explore interactive client-side demonstrations using `coatless-quarto/pyodide`
- [ ] Verify responsive layouts and mobile rendering across card grids and navigation

---

### Track 3: Accessibility, Compliance & Site Verification
- [x] Configure automated Axe Core accessibility auditing (`axe: true` in Quarto build)
- [x] Establish accessibility statement (`accessibility.qmd`) and feedback reporting
- [x] Author content licensing terms (`license.qmd`, CC BY-SA 4.0)
- [ ] Audit all internal and external link targets to ensure zero broken URLs
- [ ] Verify RSS/Atom syndication feed output (`blog.xml`)
- [ ] Keep downloadable CV and résumé PDFs in `assets/docs/` current with latest credentials
