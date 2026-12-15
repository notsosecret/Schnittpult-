# Clipwerk

Single-file web app: everything lives in `app/index.html` (served at https://clipwerk.online/app/). The homepage `index.html` is the English landing page.

## Workflow rules
- After finishing every task, always deploy: commit and push to `main` without waiting to be asked.
- Bump the version line in `<p id="ver">` in `app/index.html` (format: `Version X.Y · Stand DD.MM.YYYY HH:MM` (no time zone label)) with each change. Take the time from the shell (`TZ=Europe/Berlin date '+%d.%m.%Y %H:%M'`), never guess it, so "Stand" is never in the future.
- The uptime line ("Uptime seit Commit") counts from the latest commit on `main`, read from the GitHub API at runtime. Only if that fails does it fall back to the separate Worker (`<worker-url>/uptime`, field `deployedAt`).
