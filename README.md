# Mengke Zhang · Academic Homepage

[English homepage](https://zmkshakespar.github.io/) · [中文主页](https://zmkshakespar.github.io/zh/)

The English and Chinese pages share a compact academic profile with news, selected publications, education, research internships, industry internships, and honors. The layout takes inspiration from [Tianyi Yang’s homepage](https://young-tianyi.github.io/).

## Updating content

- Edit both languages in `_data/homepage.yml`. Each publication has a stable anchor ID, title, authors, venue, figure, alt text, and short summary. Add public resource links as they become available.
- Keep the email address, Google Scholar URL, and GitHub username in `_config.yml`.
- Place publication figures in `images/` and downloadable documents in `files/`. Clicking a publication thumbnail opens the figure at full size.
- The pages in `_pages/about.md` and `_pages/about_zh.md` use `_layouts/academic.html` and `assets/css/academic.css`.

## Local development

```sh
bundle install
bundle exec jekyll serve
```

Preview the [English](http://127.0.0.1:4000/) and [Chinese](http://127.0.0.1:4000/zh/) pages. Run `bundle exec jekyll build` for a production build.

## Deployment

GitHub Pages builds from the root of the `main` branch. The [OpenDepth project site](https://zmkshakespar.github.io/OpenDepth/) deploys separately.

## License and attribution

See [LICENSE](LICENSE) for the MIT license. The repository retains theme components from [WowPage](https://selen-suyue.github.io/) and [AcademicPages](https://github.com/academicpages/academicpages.github.io).
