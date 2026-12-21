# Kevin George

Personal site for https://kevingeo11.github.io/ using Jekyll 4, al-folio and Jekyll Scholar.

## Local preview

With Ruby 4.0 and Bundler installed, run the following in the repository root.

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open http://localhost:4000/. Restart Jekyll after editing `_config.yml`.

## Publishing

1. Open [Pages settings](https://github.com/kevingeo11/kevingeo11.github.io/settings/pages) and choose **GitHub Actions** as the source under **Build and deployment**.
2. Commit the source files, including `.github/workflows/pages.yml` and `Gemfile.lock`, and push to `main`. Leave `_site` untracked.
3. Check the [Actions tab](https://github.com/kevingeo11/kevingeo11.github.io/actions) for the deployment. Future pushes to `main` rebuild the site automatically.

The workflow runs a full Bundler build so that both the al-folio theme and Jekyll Scholar are available. The root domain is configured in `_config.yml` with an empty base URL.

## Editing the site

- Update your bio in `_pages/about.md`, your research in `_data/topics.yml`, and your public CV in `_pages/cv.md`.
- Edit `_bibliography/papers.bib` to update the publication list. Add `selected = {true}` for homepage papers. Supply a DOI or URL for each record. The bibliography is maintained locally and does not sync from Google Scholar.
- Add a dated Markdown file in `_news` for announcements. The home page displays the three most recent entries.
- Contact and social links are in `_config.yml`. Replace `assets/img/kevin-george.jpg` to change the portrait.
- The [al-folio](https://github.com/alshedivat/al-folio) core gem provides the default and page layouts, selected papers and news. Local templates customize the header, footer, profile and publication entries. Styling is in `assets/css/site.css`.

The portrait comes from [Kevin’s Chalmers profile](https://www.chalmers.se/en/persons/kevinge/). Manrope is included with its SIL Open Font License in `assets/fonts`. The layout takes inspiration from [Sumantrak Mukherjee’s site](https://sumantrak.de/).
