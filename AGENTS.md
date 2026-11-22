# AGENTS.md

`bluebox` is a personal Fedora Atomic (Silverblue) OS image built with [BlueBuild](https://blue-build.org).
CI builds it and publishes it to `ghcr.io/gabrielgry/bluebox:latest`, and the owner's machine boots that image.
A broken build or a broken image affects a real system, so be careful with every change.

## How the build works

- The entry point is [recipes/recipe.yml](recipes/recipe.yml). It sets the base image (`ghcr.io/ublue-os/silverblue-nvidia`) and `image-version` (the Fedora release), then pulls in each feature with `from-file: partials/<name>.yml`.
- BlueBuild turns the recipe into a Containerfile. Each module becomes one `RUN` step, executed in the order listed.
- [.github/workflows/build.yml](.github/workflows/build.yml) runs `blue-build/github-action` on push, on PRs, daily at 06:00 UTC and on manual dispatch. Changes to `**.md` files do not trigger a build. Dependabot bumps the action version.
- The image is signed with cosign. The public key is [cosign.pub](cosign.pub) and the private key is the `SIGNING_SECRET` repo secret.

## Layout

| Path | Purpose |
| --- | --- |
| `recipes/recipe.yml` | Main recipe: base image, Fedora version, list of partials, `signing` module last |
| `recipes/partials/*.yml` | One feature per file. Each is a module list (`modules:`) |
| `files/system/<feature>/` | Files copied into the image root by a `files` module (`source: system/<feature>`, `destination: /`). The tree mirrors the target filesystem |
| `files/scripts/*.sh` | Scripts run by `type: script` → `scripts:` |
| `files/dnf/*.repo` | Repo files referenced by `type: dnf` → `repos.files` |
| `files/gschema-overrides/` | GSettings overrides for the `gschema-overrides` module |
| `modules/` | Local custom modules (currently empty) |

Some partials exist but are not referenced in `recipe.yml`, such as `1password.yml` and `cosmic-desktop.yml`. Check the recipe before assuming a partial is active.

## Conventions

- **Adding a feature:** create `recipes/partials/<feature>.yml` that starts with the module-list schema header, put its files under `files/system/<feature>/`, then add `- from-file: partials/<feature>.yml` to `recipe.yml` above `type: signing`.

  ```yaml
  ---
  # yaml-language-server: $schema=https://schema.blue-build.org/module-list-v1.json

  modules:
    - type: dnf
      install:
        packages:
          - example
  ```

- **Prefer declarative modules over scripts.** Use `dnf` for packages, including RPMs from a URL, `repos.files`, `repos.copr` and `repos.keys`. Use `systemd` to enable units, and `files`, `fonts`, `gnome-extensions`, `default-flatpaks`, `kargs` and `gschema-overrides` for what they cover. Use `script` only when no module fits.
- **Scripts** in `files/scripts/` need a `#!/usr/bin/env bash` shebang and `set -euo pipefail`. They run as root at build time, without systemd and without a user session. Keep failures visible: use `curl -fsSL` (not `-s` alone, which hides errors) and add `--retry` for network calls.
- **Runtime setup** that needs real users or state, such as adding wheel users to the `docker`/`libvirt` groups or configuring GRUB/rEFInd, is done by oneshot systemd units named `bluebox-*.service` in `files/system/<feature>/usr/lib/systemd/system/`. Their helper scripts live in `usr/share/ublue-os/bin/bluebox-*`. Helper scripts must be committed executable (`git update-index --chmod=+x <file>`).
- **Appending to `/etc/environment`:** use the existing pattern so the file always ends with a newline:
  `sed -i -e '$a\' /etc/environment && printf 'VAR=value\n' >> /etc/environment`
- Write commit messages in English, as short imperative summaries (e.g. `Add Docker`, `Fix refind theme setup`).
- Do not add `Co-Authored-By` trailers or any other AI or agent attribution to commit messages or PR descriptions.

## Validating changes

The `bluebuild` CLI, `podman` and `docker` are installed locally. Run every command from the repo root.

```bash
bluebuild validate recipes/recipe.yml                    # schema check: run before every commit
bluebuild generate recipes/recipe.yml -o Containerfile   # inspect the generated Containerfile
```

Generated artifacts (`/Containerfile`, `/.bluebuild-scripts_*`) and CI logs saved under `/logs/` are gitignored. Never commit them.

## Local build

Pick the cheapest check that covers the change. A full build pulls a multi-GB base image and takes a long time.

### 1. Test a single script in the base image (fast)

When you change something in `files/scripts/`, run the script in a throwaway container of the same base image instead of building everything. Use the `image-version` from `recipe.yml` as the tag:

```bash
podman run --rm -it \
  -v "$PWD/files:/tmp/files:ro,Z" \
  ghcr.io/ublue-os/silverblue-nvidia:45 \
  bash /tmp/files/scripts/install-bitwarden.sh
```

This does not include packages installed by earlier modules in the recipe. If the script depends on them, install them in the container first or do a full build.

### 2. Full image build

```bash
bluebuild --log-out logs build -B podman recipes/recipe.yml
```

- `-B podman` uses rootless podman, so no root is needed.
- `--log-out logs` writes the build log to `logs/`, which is gitignored. It is a global option, so it must come **before** `build`.
- Do **not** pass `--push`. Pushing would overwrite the published image.
- You need roughly 30 GB free in podman's storage (`~/.local/share/containers`) and in `/tmp`. Use `--tempdir <dir>` if `/tmp` is small.
- The build pulls the base image and the `ghcr.io/blue-build/modules/*` images, and every module's own downloads, so it needs network access.
- The build validates the recipe first, so it also fails on schema errors.

Afterwards, find the image with `podman images | grep bluebox` and inspect it without booting it:

```bash
podman run --rm -it <image> bash             # look around the built filesystem
podman run --rm <image> rpm -q bitwarden     # check that a package landed
podman run --rm <image> ls -l /usr/bin/bw    # check that a file landed
```

Clean up afterwards with `podman image rm <image>` or `bluebuild prune`.

### 3. Booting a local build (owner only)

`bluebuild switch recipes/recipe.yml` builds the image and rebases the **host** onto it with rpm-ostree, and `--reboot` reboots the machine. This changes the owner's running system. Never run it, or `rpm-ostree rebase`, unless the owner explicitly asks. If a rebased deployment is broken, the owner can boot the previous deployment from the boot menu or run `rpm-ostree rollback`.

When a CI build fails, find the failing step by searching the log for `ERROR` and `Failed to run`. Each module appears as `#<n> [stage-… N/M] RUN … run_module.sh '<type>' '<json config>'`.

## Gotchas

- **Fedora version bumps** (`image-version`) often break package names, because packages get renamed or removed between releases. Check every `dnf` package list after a bump.
- **Unauthenticated GitHub API calls** during the build (e.g. in `install-bitwarden.sh`) can hit rate limits on shared CI runners and fail at random. Prefer stable vendor download URLs or pinned versions.
- Building from a moving target (latest release, `git clone` of a branch) makes builds non-reproducible. Remove `.git` directories and unneeded files after cloning, as `refind.yml` does.
- The base is the NVIDIA variant. Kernel arguments for NVIDIA are in `partials/nvidia.yml`.

## Safety

- Never commit `cosign.key` / `cosign.private` or any other secret.
- Do not push, open PRs or trigger workflows unless asked. Every push to `main` rebuilds and publishes the image the owner boots from.
