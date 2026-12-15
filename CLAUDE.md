# Schnittpult

Single-file web app: everything lives in `index.html`.

## Workflow rules
- After finishing every task, always deploy: commit and push to `main` without waiting to be asked.
- Bump the version line in `<p id="ver">` (format: `Version X.Y · Stand DD.MM.YYYY HH:MM (MEZ)`) with each change.
- The "Uptime seit Deploy" line comes from the separate Worker (`<worker-url>/uptime`, field `deployedAt`), not from this repo. Pushing `index.html` does not reset it; the Worker has to be redeployed separately.
