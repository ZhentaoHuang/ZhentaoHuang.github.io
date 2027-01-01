# zhentaohuang.github.io

[![Zhentao Huang, 3D vision and neural rendering, PhD student at the University of Guelph](assets/img/og_image.jpg)](https://zhentaohuang.github.io)

Source of my personal website, **[zhentaohuang.github.io](https://zhentaohuang.github.io)**.

I'm a PhD student at the University of Guelph working on 3D reconstruction and neural rendering. If you came here looking for research code, start with:

- [Textured-GS](https://github.com/ZhentaoHuang/Textured-GS): Gaussian Splatting with spatially defined color and opacity (Graphics Interface 2025)
- [SealD-NeRF](https://github.com/ZhentaoHuang/SealD-NeRF): interactive pixel-level editing for dynamic neural radiance fields

The full list of papers is on the [publications page](https://zhentaohuang.github.io/publications/).

## Editing the site

| What                                            | Where                                      |
| ----------------------------------------------- | ------------------------------------------ |
| Homepage text, availability line, featured work | `_pages/about.md`                          |
| Contact links, CV and LinkedIn buttons          | `_data/socials.yml`                        |
| Publications                                    | `_bibliography/papers.bib`                 |
| News                                            | `_news/`                                   |
| Code page                                       | `_data/repositories.yml`                   |
| Title, description and image for shared links   | `_config.yml`, `_includes/metadata.liquid` |

To preview locally with Docker, run `docker compose up -d` and open <http://localhost:8080>. After changing `_config.yml`, run `docker compose restart`.

Pushing to `main` builds and publishes the site with GitHub Actions.

## Credits

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme, both under the MIT license. The theme's license is kept in [LICENSE](LICENSE), and its documentation in [docs](docs/README.md). The documentation covers the whole theme, so some of the demo files it mentions are not in this repository.
