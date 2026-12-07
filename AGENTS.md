# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This formula installs and configures Git BASH (Git for Windows) on Windows. All states are Windows-only. The `git-bash` state includes `git-bash.package` and `git-bash.config`. `git-bash.package.install` installs Git BASH. It extracts a `tar.bz2` archive or runs an `exe` installer, depending on the download URL. If `pkg:download_uri` is empty, it queries the GitHub API for the latest `git-for-windows/git` release asset. `git-bash.config.file` writes `etc\profile.d\corporate.sh` (banner and extra profile lines), sets `core`, `http` options in `etc\gitconfig`, and creates Desktop and Start Menu shortcuts. `git-bash.clean`, `git-bash.config.clean`, and `git-bash.package.clean` reverse these steps. Settings come from the `git-bash:lookup` pillar: `pkg:download_uri`, `pkg:download_sig`, `pkg:archive_type` (default `exe`), `config:install_root` (default `C:\Program Files\Git`), `config:banner_text`, and `config:extra_profile_lines`. The `windows` job in `test.yml` tests the `git-bash` state on `windows-2022` and `windows-2025`. The `verify-shortcut-integration` job runs on `windows-2022`.

### Formula-specific files

- `git-bash/_mapdata/init.sls` (`git-bash._mapdata`): writes the rendered `mapdata` to `C:\temp\salt_mapdata_dump.yaml` on Windows, or `/tmp/salt_mapdata_dump.yaml` elsewhere. Kitchen runs it.
- `git-bash/files/default/corporate.sh.tmpl`: the template for `corporate.sh`. `config/file.sls` passes `git_bash` (the `mapdata`) to it as context.
- `tests/pillar/git-bash/`: the test pillar. It sets `lookup:pkg:download_uri` to an `exe` installer URL, so the test run uses the `exe` branch. `kitchen.yml` uses this directory.

### Deviations from the salt-formula profile

- The only Salt test job is `windows`, which calls `test-salt-windows.yml`. There is no Linux job.
- `test.yml` also has the `verify-shortcut-integration` job. It runs on `windows-2022`. It sets up Ruby 3.2, deletes `Gemfile.lock`, runs `bundle install --full-index`, and installs Salt with `choco install saltminion`. Then it runs `bundle exec kitchen converge default` and `bundle exec kitchen verify default`, and it uploads `.kitchen/logs/` as `kitchen-logs`. `kitchen.yml` uses the `exec` driver, the `salt_solo` provisioner with `tests/pillar/git-bash`, and the `inspec` verifier. Its `default` suite runs the states `git-bash._mapdata` and `git-bash`. This job really installs Git BASH and creates the shortcuts, unlike the `windows` job, which runs with `mock=True`. The `Gemfile` pins the Kitchen gems. When you rename or add states, or change the settings under `tests/pillar/git-bash/`, update the `state_top` list in `kitchen.yml`. When you change the shortcut or file paths in `config/file.sls`, check that the job still passes. The repository has no InSpec controls, so `kitchen verify` has none to run.
