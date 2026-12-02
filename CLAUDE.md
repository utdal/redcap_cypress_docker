# UTD REDCap Cypress validation: instructions for Claude Code

This repo is a UTD fork of Vanderbilt's `redcap_cypress_docker` with a UTD overlay. Read `START-HERE.md` first. It is the source of truth for the procedures below.

## Hard rules

1. **Never test against production REDCap.** This environment is local Docker only.
2. **Never handle REDCap Community credentials.** `./utd-run.sh` prompts for them when it downloads a new REDCap version. Stop and ask the user to run that step in their own Terminal. Do not ask for the password in chat and do not try to script around the prompt.
3. **Never edit Vanderbilt's files**: `run.sh`, `update.sh`, `redcap_docker/` (including `docker-compose.yml` and the Dockerfile), `redcap_cypress/`, `redcap_cypress/redcap_rsvc/`. All UTD changes go in `utd/` and the `utd-*.sh` wrappers. The only exception is generated, git-ignored files such as `cypress.env.json`.
4. **Always use the wrappers:** `./utd-run.sh` and `./utd-update.sh`, never `run.sh` or `update.sh` directly. The wrappers install the overlay first.
5. **Ask before destructive or shared-state actions:** `docker compose down -v` (wipes the database), deleting anything in `redcap_source/` or any `validation_archive*` folder, `git push`, remote changes, and `git checkout --`/`reset` on files other than the two noted below. Do not commit or push unless asked.
6. **Never commit** REDCap source or zips, `node_modules`, credentials, `cypress.env.json`, or validation evidence (reports, videos, screenshots).

## Routine run

1. Confirm Docker works (`docker ps`). If it does not, tell the user to start Rancher Desktop.
2. `./utd-run.sh` installs the overlay, installs Mochawesome if missing, starts the containers, and **ends by opening the Cypress GUI, which blocks the terminal.** For unattended work, let it reach the GUI, then stop it (`pkill -f cypress`) and use headless runs.
3. Run checks (all must pass):
   ```bash
   docker ps
   curl -I http://localhost:8080
   docker exec redcap_docker-app-1 php -m | grep -E "imagick|gd|mysqli|zip"
   docker exec redcap_docker-app-1 ps aux | grep cron
   docker exec redcap_docker-app-1 ls -ld /var/redcap_files
   ```
   Do not add `-t` to `docker exec` when piping.
4. Run tests headless from `redcap_cypress/`. Baseline (expect `1 passing`):
   ```bash
   npx cypress run --spec "redcap_rsvc/Feature Tests/A/Configuration Check_1/A.1.1.0100. - Run Configuration Check.feature" --browser electron --reporter mochawesome --reporter-options "reportDir=cypress/reports,overwrite=false,html=true,json=true"
   ```
   Replace `--spec` with any feature file or folder for other runs. **Use `--browser electron`, not Chrome:** Chrome 158+ with Cypress 15.21.1 stops with `* is not a valid URL` when opening a second spec (Cypress issue #35195, fixed in 16.3.0). The toolkit stays on Cypress 15, so do not upgrade Cypress to work around it.
5. **Full suite** (all core RSVC tests, tiers A, B and C; long-running, so confirm with the user first and archive old reports/videos before starting). From `redcap_cypress/`:
   ```bash
   caffeinate -i npx cypress run --browser electron --spec "redcap_rsvc/Feature Tests/[ABC]/*/*.feature" --config excludeSpecPattern="**/*REDUNDANT*.feature" --reporter mochawesome --reporter-options "reportDir=cypress/reports,overwrite=false,html=true,json=true"
   ```
   Use `A`, `B` or `C` in place of `[ABC]` to run one tier. `excludeSpecPattern` skips `REDUNDANT` files. Retries are on (`runMode: 1`). This has not been timed on 17.
6. Report results as text: pass/fail counts, failing spec names, and the first error for each failure. A failed step is not automatically a REDCap defect; flag changed test wording (see Upgrade, step 8) separately.

## Upgrade to a new REDCap version (START-HERE.md Part 3)

1. Record the current REDCap version and git commit hashes for `redcap_cypress_docker`, `redcap_cypress` and `redcap_rsvc`.
2. Put RSVC back on `staging` (`git checkout staging` in `redcap_cypress/redcap_rsvc`). `update.sh` stops early if RSVC is on a tag.
3. `./utd-update.sh`. It already discards local changes to `redcap_cypress/package.json` and `package-lock.json` first. If `git pull` stops on a file whose only change is a mode change (for example `copy-redcap-source-to-container.sh`), `git checkout -- <that file>` is safe.
4. Check `redcap_version` in `redcap_cypress/cypress.env.json.example`. `run.sh` reads the version from this file.
5. Pin RSVC to the matching release tag (`git fetch --tags; git tag | sort -V | tail`) for official validation. If no tag exists, stay on `staging` and record that.
6. Compare `redcap_cypress/cypress.env.json` with the `.example` file and add any new keys. Keep the local `temp_folder` (`/var/www/html/temp`). Without a REDCap+ key, set `"skip_redcap_plus_tests": true`.
7. Fresh database if the user agrees (`cd redcap_docker && docker compose down -v`), then `./utd-run.sh` (the user types credentials if it downloads REDCap), then the routine checks and the baseline headless test.
8. Expect some failures from changed or removed test steps between versions. See the toolkit `CHANGELOG.md`.

## Known gotchas

- `./update.sh: Permission denied` after an update: the script restarted itself. Re-run `./utd-update.sh`.
- App container exits at start with a `crond.pid` permission error: the last line of `utd/utd-additions.Dockerfile` must be `sudo cron && /docker-entrypoint.sh`.
- Chrome 158+ with Cypress 15.21.1 fails on the second spec with `* is not a valid URL`. Use `--browser electron` for headless runs. `run.sh` hard-codes Chrome for the interactive window.
- Interactive Cypress window can crash its Chrome tab, and the Configuration Check may then report `redcap_config` missing. Use headless runs.
- `utd-run.sh` on a fresh clone first clones the Vanderbilt repos (needs GitHub SSH), then installs the overlay, then runs `run.sh`.
- Ports 8080, 3400, 1025 and 8025 are shared. Two copies of the environment cannot run at once.
- Git lock files (`.git/index.lock`) can be left behind. Check that no git process is running before removing them.

## Evidence to record for each validation run

REDCap version tested; browser used (Electron) and `npx cypress --version`; git commit hashes (`redcap_cypress_docker`, `redcap_cypress`, `redcap_rsvc`) and the RSVC tag or branch; execution date; database mode (fresh or persistent); locations of reports, videos and screenshots under `redcap_cypress/cypress/`. Manual review notes come from the user.

## Starter prompts the user can give

- "Run the baseline validation check and report the results."
- "Upgrade this environment to REDCap X.Y.Z following CLAUDE.md. Stop when you need my credentials."
- "Run the feature tests in `<folder>` headless and summarize failures."
