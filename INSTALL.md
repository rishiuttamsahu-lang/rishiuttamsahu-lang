# Install

1. Extract the ZIP.
2. Copy `README.md`, `assets/`, and `.github/workflows/snake.yml` into the root of your GitHub profile repository.
3. In GitHub, open **Settings → Actions → General → Workflow permissions** and allow read/write permissions if the workflow is not already allowed to publish.
4. Open **Actions → Generate contribution snake → Run workflow** once. It will also refresh automatically every 12 hours.
5. Commit and push the files to the `main` branch.

The README keeps the original minimal header and project gallery, then adds a compact animated toolbox, a learn/make/improve loop, the live contribution snake, and a contact footer. SVG artwork is local; the contribution snake is generated into the `output` branch by GitHub Actions.
