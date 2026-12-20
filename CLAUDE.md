# Notes for AI coding assistants

- `main` is protected: work on a branch, open a pull request, and wait for the **build** check
  (Docker build plus smoke test) to pass. Pull requests are squash-merged.
- The app is Flask with SQLite at `/data/accounts.db`. APP_USERNAME and APP_PASSWORD are required; the container refuses to start without them. Never store passwords from imported exports.
- `entrypoint.sh` runs the app as PUID:PGID (Unraid uses 99:100) and fixes `/data` ownership.
  The smoke test in `.github/workflows/docker.yml` checks this; extend it when you add a route
  or change login behaviour.
- Keep the README, `docker-compose.yml` and the Unraid template in `unraid/` in step when you
  change ports, environment variables or the image name.
- Releases: `gh release create vX.Y.Z --generate-notes` on `main`. The tag publishes
  `:X.Y.Z` and `:X.Y` images next to `:latest`.
