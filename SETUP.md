# Setup instructions

## 1. Use this as your profile README

1. Open https://github.com/PamathMandinu/PamathMandinu
2. Replace the repository's `README.md` with the supplied `README.md`.
3. Commit the changes to the default branch (usually `main`).

The repository name must exactly match your GitHub username: `PamathMandinu`.

## 2. Enable the contribution snake workflow

1. In the same repository, create this path:
   `.github/workflows/snake.yml`
2. Paste the supplied `snake.yml` content into that file.
3. Commit and push it to the default branch.
4. Open the repository's **Settings → Actions → General**.
5. Under **Workflow permissions**, allow workflows to have read and write permissions to repository contents, then save.
6. Open the **Actions** tab.
7. Select **Generate Contribution Snake** and choose **Run workflow**.
8. Wait for the workflow to complete successfully.
9. Confirm that an `output` branch has been created and contains the generated SVG files.

The README image uses the `output` branch. It will appear after the workflow has generated and published the file.

## 3. Update your contact links

No LinkedIn URL or public contact email was supplied, so this version intentionally omits those links. Add them later only when you have the exact URLs you want to publish.

## 4. Featured project links

The project names and descriptions are included, but direct repository URLs were not supplied or verified. The README links to your repositories page instead of guessing project URLs.

## 5. External services used

- Typing animation: https://readme-typing-svg.demolab.com/
- Skill icons: https://skillicons.dev/
- GitHub stats: https://github-readme-stats.vercel.app/
- Streak stats: https://streak-stats.demolab.com/
- Activity graph: https://github-readme-activity-graph.vercel.app/
- Profile view counter: https://komarev.com/ghpvc/
- Header/footer artwork: https://capsule-render.vercel.app/
- Contribution snake action: https://github.com/Platane/snk
- GitHub Pages publishing action: https://github.com/crazy-max/ghaction-github-pages

## 6. Notes

- GitHub README files support Markdown and a subset of HTML; they do not run JavaScript or custom CSS.
- External stats and animation services may occasionally be unavailable or rate-limited.
- GitHub language statistics are repository-language estimates, not a measure of skill.
- Private repository statistics are not included by default.
