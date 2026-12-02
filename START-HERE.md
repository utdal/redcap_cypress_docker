# UTD REDCap Cypress Validation: Start Here

Local REDCap validation environment built on the [Vanderbilt REDCap Cypress toolkit](https://github.com/vanderbilt-redcap/redcap_cypress_docker), with a UTD overlay (cron, ImageMagick, Ghostscript, secure file storage).

> **Never run automated tests against production REDCap.** Automated tests supplement manual validation; they do not replace it.

**Golden rule:** always use `./utd-run.sh` and `./utd-update.sh`, never `run.sh` or `update.sh` directly. The UTD versions apply our overlay first.

---

## Part 1. One-time setup

Do this once on a new computer.

1. **Install** Rancher Desktop (or Docker Desktop), Git, and Node.js. Open Rancher Desktop and wait until it is running.
2. **Set up GitHub SSH access.** In Terminal:
   ```bash
   ssh-keygen
   ```
   Add the public key (`~/.ssh/id_ed25519.pub` or `id_rsa.pub`) to your GitHub account: [instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh). Then check it works:
   ```bash
   ssh -T git@github.com
   ```
3. **Get this folder.** Clone the UTD repository (your GitHub account needs access to the `utdal` organization):
   ```bash
   cd ~/Documents
   git clone -b utd-overlay git@github.com:utdal/redcap_cypress_docker.git
   ```
   (If someone sent you a zip instead, unzip it to `~/Documents/redcap_cypress_docker`.)
4. **First start.** On a fresh clone, the script first clones the Vanderbilt test repositories, so GitHub SSH access must work:
   ```bash
   cd ~/Documents/redcap_cypress_docker
   ./utd-run.sh
   ```
   When asked, enter your **REDCap Community credentials** (needed to download REDCap). The first run takes a while: it downloads REDCap, builds containers, and launches Cypress.
5. **Check it worked** (open a second Terminal window):
   ```bash
   docker ps
   curl -I http://localhost:8080
   docker exec redcap_docker-app-1 php -m | grep -E "imagick|gd|mysqli|zip"
   docker exec redcap_docker-app-1 ps aux | grep cron
   docker exec redcap_docker-app-1 ls -ld /var/redcap_files
   ```
   You should see the containers listed, an HTTP response, the four PHP extensions, a cron process, and the folder. (Do not add `-t` to these commands; it fails when piping.)
6. **Set the secure file path in REDCap** to `/var/redcap_files`.
   - Log in to REDCap at http://localhost:8080 as an administrator and open Control Center.
   - Open File Upload Settings.
   - Find Storage Configuration Settings, then Local Server File Storage.
   - In SET LOCAL FILE STORAGE LOCATION, enter /var/redcap_files/. Blank means the default, /var/www/html/edocs/.
   - Click Save Changes at the bottom of the page.

---

## Part 2. Each validation run

1. Open Rancher Desktop and wait until it is running.
2. Start the environment:
   ```bash
   cd ~/Documents/redcap_cypress_docker
   ./utd-run.sh
   ```
   Want to keep the database between restarts (for troubleshooting)? Use `UTD_PERSIST_DB=1 ./utd-run.sh`. Otherwise every run starts with a fresh database, which is best for clean validation.
3. In Cypress, select the feature tests, run them, and review the screenshots, videos and failures.
   **Prefer headless runs for evidence.** They print a plain-text pass/fail summary and save the report and video automatically. In a second Terminal:
   ```bash
   cd ~/Documents/redcap_cypress_docker/redcap_cypress
   npx cypress run --spec "redcap_rsvc/Feature Tests/A/Configuration Check_1/A.1.1.0100. - Run Configuration Check.feature" --browser electron --reporter mochawesome --reporter-options "reportDir=cypress/reports,overwrite=false,html=true,json=true"
   ```
   Replace the `--spec` path with any feature file or folder. A passing run ends with `All specs passed!`.

   **Use Electron, not Chrome, for headless runs.** With Cypress 15.21.1, Chrome 158 and later can stop with `* is not a valid URL` when it opens a second spec (Cypress issue #35195, fixed in Cypress 16.3.0). The toolkit stays on Cypress 15, so the `--browser electron` option avoids it. Record the browser you used (see Part 4).
4. Review failures **manually**. A failed automated step is not always a REDCap defect.
5. Save your evidence (Part 4).

### Run the whole validation suite headless

The core RSVC tests are in three tiers (folders `A`, `B` and `C`; roughly 360 feature files in total). To run all of them, from `redcap_cypress/`:

```bash
caffeinate -i npx cypress run --browser electron --spec "redcap_rsvc/Feature Tests/[ABC]/*/*.feature" --config excludeSpecPattern="**/*REDUNDANT*.feature" --reporter mochawesome --reporter-options "reportDir=cypress/reports,overwrite=false,html=true,json=true"
```

To run one tier at a time, replace `[ABC]` with `A`, `B` or `C`. For example, tier A only:

```bash
caffeinate -i npx cypress run --browser electron --spec "redcap_rsvc/Feature Tests/A/*/*.feature" --config excludeSpecPattern="**/*REDUNDANT*.feature" --reporter mochawesome --reporter-options "reportDir=cypress/reports,overwrite=false,html=true,json=true"
```

Notes:

- **It takes a long time** (plan for hours; we have not timed a full run on 17). `caffeinate -i` keeps the Mac awake while it runs. Do not close the Terminal window.
- `excludeSpecPattern` skips the files marked `REDUNDANT`, matching what the config normally does.
- Reports and videos are saved per spec in `redcap_cypress/cypress/reports` and `cypress/videos`. Each run creates many files, so archive old ones first (Part 4).
- Failed tests are retried once automatically (`runMode: 1`), so a test that fails then passes still shows as passing.
- Review every failure manually, then merge the reports (Part 4).

Useful addresses: REDCap http://localhost:8080, Mailhog (captured email) http://localhost:8025.

---

## Part 3. Upgrading to a new REDCap version (e.g. 16 to 17)

Never delete the repo. Follow these steps in order.

1. **Record the current state:** REDCap version, and git commit hashes for `redcap_cypress_docker`, `redcap_cypress` and `redcap_rsvc`.
2. **Return RSVC to staging** so the update can run (it stops early if RSVC is on a tag):
   ```bash
   cd ~/Documents/redcap_cypress_docker/redcap_cypress/redcap_rsvc
   git checkout staging
   cd ~/Documents/redcap_cypress_docker
   ```
3. **Update everything:**
   ```bash
   ./utd-update.sh
   ```
   If it stops with a message about local changes, see Part 6. (`utd-update.sh` already discards local changes to `package.json` and `package-lock.json`; `utd-run.sh` reinstalls Mochawesome afterwards.)
4. **Check the REDCap version.** Open `redcap_cypress/cypress.env.json.example` and confirm the `"redcap_version"` line is the version you want to test. To test a different version, edit that value. (`run.sh` reads the version from this file.)
5. **Pin the RSVC tests to your REDCap version.** `staging` holds tests being written for the *next* LTS, so for official validation use the release tag that matches your REDCap version:
   ```bash
   cd redcap_cypress/redcap_rsvc
   git fetch --tags
   git tag | sort -V | tail
   git checkout V17.5.10-ABC      # use the tag that matches your version
   cd ../..
   ```
   If there is no tag for your version, stay on `staging` and write that in your validation notes.
6. **Compare your env file with the example.** `cypress.env.json` is created once and can fall out of date. Compare:
   ```bash
   diff redcap_cypress/cypress.env.json redcap_cypress/cypress.env.json.example
   ```
   Add any **new keys** from the example to `cypress.env.json` (recently: `redcap_plus_subscription_key` and `skip_redcap_plus_tests`). Do **not** copy the example's `temp_folder` line; keep yours (`/var/www/html/temp`). If you have no REDCap+ key, set `"skip_redcap_plus_tests": true`.
7. **Fresh database** (recommended for a major upgrade):
   ```bash
   cd redcap_docker && docker compose down -v && cd ..
   ```
8. **Start and check:**
   ```bash
   ./utd-run.sh
   ```
   Then repeat the checks from Part 1, step 5, and confirm the version in REDCap Control Center. Next, run the Configuration Check headless (command in Part 2). A good result is **1 passing** (confirmed on REDCap 17.5.10 with Cypress 15.21.1).
9. **Expect some test wording changes.** Recent versions removed and tightened test steps (for example, stricter table matching, and `I add an event named...` steps removed). Existing feature tests may need rewording. See the [changelog](https://github.com/vanderbilt-redcap/redcap_cypress_docker/blob/main/CHANGELOG.md).

**If something fails**

- *Build error:* read the build log first. New REDCap versions can need different PHP extensions, set in `utd/docker-compose.override.yml`.
- *Old data or old version showing:* remove leftovers with `docker volume ls` and `docker ps -a`, and delete the old `redcap_source/redcap_vOLD` folder.
- *Cron problems:* see Troubleshooting.

---

## Part 4. Reports and evidence

The Mochawesome report packages are installed automatically by `./utd-run.sh`, and our `cypress.config.js` already uses them. Headless runs write JSON and HTML reports to `redcap_cypress/cypress/reports/`. To combine them, from `redcap_cypress/`:

```bash
npx mochawesome-merge cypress/reports/*.json > cypress/reports/merged-report.json
npx marge cypress/reports/merged-report.json     # HTML goes to ./mochawesome-report
```

**Keep for every validation run:**

- [ ] Screenshots and videos
- [ ] Mochawesome reports
- [ ] REDCap version tested
- [ ] Browser used (Electron) and Cypress version (`npx cypress --version`)
- [ ] Git commit hashes (`redcap_cypress_docker`, `redcap_cypress`, `redcap_rsvc`) and the RSVC tag or branch used
- [ ] Execution date
- [ ] Database mode (fresh or persistent)
- [ ] Manual review notes

---

## Part 5. Command cheat sheet

| Task | Command |
|---|---|
| Run the environment | `./utd-run.sh` |
| Keep the database between restarts | `UTD_PERSIST_DB=1 ./utd-run.sh` |
| Update the toolkit and tests | `./utd-update.sh` |
| Start with a fresh database | `cd redcap_docker && docker compose down -v` |
| Test external storage (SFTP, Azurite, WebDAV, GCS, MinIO) | `cd redcap_docker && docker compose --profile external-storage up -d` |
| Make a clean zip to share | `./utd-package.sh` |

External storage services stay off unless you start them as above.

---

## Part 6. Troubleshooting

| Problem | Fix |
|---|---|
| Docker not reachable | `docker ps`, then `docker context use default` |
| Cypress hung | `pkill -f cypress` |
| GitHub access fails | `ssh -T git@github.com` |
| Port in use (8080, 3400, 1025, 8025) | Change the left side of the port mapping only |
| Volume mount fails on macOS | Remove `:Z` from volume lines |
| Build fails on extensions or cron | Read the build log. To disable cron, set the last line of `utd/utd-additions.Dockerfile` back to `CMD ["/docker-entrypoint.sh"]` |
| Persistent DB mode errors | Needs Docker Compose 2.24+. Check with `docker compose version` |
| `update.sh` stops saying "merge the latest from staging" | RSVC is on a tag or branch. Run `git checkout staging` inside `redcap_cypress/redcap_rsvc`, then update again |
| `update.sh` stops over local changes | Run `git status` in the repo it names. If the change was an accidental edit to a Vanderbilt file, discard it with `git checkout -- <file>` and update again. Keep UTD changes in `utd/` only |
| `./update.sh: Permission denied` during an update | `update.sh` restarted itself after upstream changed it. Just run `./utd-update.sh` again |
| `git pull` complains about `copy-redcap-source-to-container.sh` | Only its file mode changed. Run `git checkout -- copy-redcap-source-to-container.sh`, then update again |
| App container exits right after starting | Run `docker logs redcap_docker-app-1`. If it says cron cannot write `crond.pid`, the last line of `utd/utd-additions.Dockerfile` must use `sudo cron` |
| Cypress stops with `* is not a valid URL` when it opens a second spec | Known bug with Chrome 158 and Cypress 15.21.1. Use `--browser electron` in headless commands |
| "No valid REDCap zip found" | Run `./utd-run.sh` in your own Terminal and type your REDCap Community username and password when prompted |

**Keep Vanderbilt's files unmodified.** `redcap_docker/docker-compose.yml`, the Dockerfile, and `run.sh`/`update.sh` should match upstream. All UTD changes live in `utd/`, so updates merge cleanly.

---

## Part 8. Running this with Claude Code (optional)

The repo includes a `CLAUDE.md` file that Claude Code reads automatically. It contains the safety rules (production, credentials, which files not to edit, what needs approval) and the same procedures as this guide.

1. Open Claude Code in `~/Documents/redcap_cypress_docker`.
2. Give it a task, for example:
   - "Run the baseline validation check and report the results."
   - "Upgrade this environment to REDCap X.Y.Z following CLAUDE.md. Stop when you need my credentials."
   - "Run the feature tests in `<folder>` headless and summarize failures."
3. When Claude Code stops for the **REDCap Community credentials**, run `./utd-run.sh` yourself in Terminal and type them there. Never paste them into the chat.
4. Review its report. Manual review and sign-off are still yours.

Claude Code will ask before destructive steps (wiping the database, deleting REDCap source or evidence, pushing to GitHub).

---

## Reference: what the UTD overlay changes

All UTD changes are in **new files** in the `utd/` folder, so upstream updates do not conflict with them. `utd/utd-prepare.sh` copies them into `redcap_docker/` on every start.

| File | Purpose |
|---|---|
| `utd/docker-compose.override.yml` | Builds from the UTD Dockerfile, enables GD/zip/mysqli, mounts secure file storage (`~/Documents/secure_redcap_files` to `/var/redcap_files`) |
| `utd/utd-additions.Dockerfile` | Adds cron, ImageMagick, Ghostscript, PDF policy fix, REDCap cron job |
| `utd/utd-prepare.sh` | Installs the overlay into `redcap_docker/` and builds `Dockerfile.utd` = upstream Dockerfile + UTD additions (re-run on every start) |
| `utd/docker-compose.persist.yml` | Optional persistent MySQL volume |
| `utd-run.sh`, `utd-update.sh`, `utd-package.sh` | Wrapper scripts |

Not changed: Vanderbilt's base image, port 8080, entrypoint, module mounts, and the Mailhog/sSMTP mail setup.

## Sharing this folder

Run `./utd-package.sh`. It writes a clean zip to your Desktop without REDCap source, `node_modules`, test output, `edocs`, or `tmp`. Add `--with-redcap` to include REDCap source (check REDCap licensing first).

---

## Part 7. Maintaining the fork (maintainer only)

Our repository is https://github.com/utdal/redcap_cypress_docker (branch `utd-overlay`). It is a fork of Vanderbilt's [redcap_cypress_docker](https://github.com/vanderbilt-redcap/redcap_cypress_docker).

**One-time remote setup** on the maintainer's machine:

```bash
git remote -v     # origin = utdal fork, upstream = Vanderbilt
git remote add upstream https://github.com/vanderbilt-redcap/redcap_cypress_docker.git    # only if missing
```

**Pull in Vanderbilt's updates** (do this before each REDCap upgrade):

```bash
git fetch upstream
git checkout utd-overlay
git merge upstream/main
git push origin utd-overlay
```

This matters because `update.sh` stops with "please merge main" if our branch is missing Vanderbilt's commits. Staff then only need `./utd-update.sh`.

**Rules for changes:**

- Keep UTD changes in `utd/` and the `utd-*.sh` wrappers. Do not edit Vanderbilt's files, so merges stay clean.
- Never commit REDCap source, REDCap zip files, credentials, or validation evidence (reports, videos, screenshots). They are git-ignored; keep it that way.
- Update `START-HERE.md` and `START-HERE.docx` together when behavior changes.
