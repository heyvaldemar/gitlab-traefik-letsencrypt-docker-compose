# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`gitlab/gitlab-ee:19.6.4-ee.0` moved to `gitlab/gitlab-ee:19.7.0-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.11] - 2026-12-19

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:2c8b5bd9fc09…` to `sha256:1b1eb5b6a581…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.10] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.9] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:87c8b42f423b…` to `sha256:2c8b5bd9fc09…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.8] - 2026-12-16

### Changed

- **`gitlab/gitlab-ee:19.6.3-ee.0` moved to `gitlab/gitlab-ee:19.6.4-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.7] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.6] - 2026-12-09

### Changed

- **`gitlab/gitlab-ee:19.6.2-ee.0` moved to `gitlab/gitlab-ee:19.6.3-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.5] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.4] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [1.9.3] - 2026-11-26

### Changed

- **`gitlab/gitlab-ee:19.6.1-ee.0` moved to `gitlab/gitlab-ee:19.6.2-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.2] - 2026-11-25

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:b60e90042aa6…` to `sha256:87c8b42f423b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.1] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.0] - 2026-11-23

### Before upgrading

- **GitLab 19.5 is a required upgrade stop.** From v1.8.6 to v1.8.27 this template ran GitLab 19.5; this release runs 19.6.1. On v1.8.5 or earlier (GitLab 19.4 or older), run v1.8.27 first and wait until Admin → Monitoring → Background migrations has nothing queued or running: GitLab 19.6 refuses to start on older data ("It is required to upgrade to the latest 19.5.x version first", the image's own `gitlab-ctl upgrade-check`). The `update.sh` of those releases does not know this, so take that step by hand: `git checkout v1.8.27`, `docker compose -f gitlab-traefik-letsencrypt-docker-compose.yml -p gitlab up -d`, and `./update.sh` once the migrations are done. From v1.8.6 on, nothing to do. Back up first as always (`gitlab-backup.sh`, which also keeps `/etc/gitlab`).

### Changed

- **GitLab 19.5.8 → 19.6.1** (`gitlab/gitlab-ee:19.6.1-ee.0`). Read by hand: the [19.6 upgrade notes](https://docs.gitlab.com/update/versions/gitlab_19_changes/#upgrade-to-196), the [19.6 release notes](https://docs.gitlab.com/releases/19/gitlab-19-6-released/), the [19.6.1 patch release](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-1-released/) and `CHANGELOG.md` at `v19.6.1-ee`. What they mean here:
  - The bundled NGINX moves from 1.31.4 to 1.31.7 (five CVEs) and now rejects a zero-size `*_buffer_size` and checks `proxy_ssl_verify` certificates by IP SAN. This template sets neither: Traefik terminates TLS and GitLab's NGINX listens on plain HTTP behind it.
  - New and tighter rate limits are on by default (repository blame 400/min per user and project, comment creation, member removal, a 900-second limit on evaluating job rules, 10 MiB of pipeline variables). An API client that worked before can now get `429 Too Many Requests`; the notes name each setting and how to change it.
  - Geo, the OpenBao policy for Secrets Manager and the multi-node Service Ping secret do not apply to this single-node, Geo-less stack; on one node the Service Ping secret is generated on the first reconfigure.
  - No new required stop (GitLab 19's are 19.2, 19.5, 19.8, 19.11), no new PostgreSQL floor (GitLab 19 needs 17, which the stack runs), no removed setting this compose file uses.
  - 19.6.1 is GitLab's critical patch for Ruby's CVE-2026-132825 (a heap overflow in string case conversion, rated Critical by Ruby). The same fix came in 19.5.8, which v1.8.27 already runs, so a deployment on v1.8.27 is not exposed while it waits for this release.

### Added

- **`update.sh` refuses to skip one of GitLab's required upgrade stops.** It compares the GitLab version the deployed release pins with the one the newest release pins; when a stop lies between them (19.2, 19.5, 19.8 or 19.11 in GitLab 19) it exits 5 before anything moves and names the newest release that runs the stop, with the command to go there. A GitLab version set in `.env` is left to whoever set it. `tests/update-stops.sh` runs it for real against a sandbox origin, each refusal also with the check cut out, in the deploy job.

## [1.8.27] - 2026-11-21

### Changed

- **`gitlab/gitlab-ee:19.5.6-ee.0` moved to `gitlab/gitlab-ee:19.5.8-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.26] - 2026-11-20

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:846a7ddaa67a…` to `sha256:b60e90042aa6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.25] - 2026-11-17

### Changed

- **`gitlab/gitlab-ee:19.5.5-ee.0` moved to `gitlab/gitlab-ee:19.5.6-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.24] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.23] - 2026-11-13

### Changed

- **`gitlab/gitlab-ee:19.5.4-ee.0` moved to `gitlab/gitlab-ee:19.5.5-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:ff87138949ad…` to `sha256:846a7ddaa67a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.22] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.21] - 2026-11-11

### Changed

- **`gitlab/gitlab-ee:19.5.3-ee.0` moved to `gitlab/gitlab-ee:19.5.4-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.8.20] - 2026-11-07

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:748a18a54d38…` to `sha256:ff87138949ad…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.19] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.18] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.17] - 2026-11-06

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:3b0cda93be7c…` to `sha256:748a18a54d38…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.16] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.15] - 2026-11-01

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:31ba9c94a03a…` to `sha256:3b0cda93be7c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.14] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.13] - 2026-10-29

### Changed

- **`gitlab/gitlab-ee:19.5.1-ee.0` moved to `gitlab/gitlab-ee:19.5.3-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.12] - 2026-10-28

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:b8faeff77126…` to `sha256:31ba9c94a03a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.11] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.10] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.9] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.8] - 2026-10-22

### Changed

- **`gitlab/gitlab-ee:19.5.0-ee.0` moved to `gitlab/gitlab-ee:19.5.1-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:a63c1ea3f6a3…` to `sha256:b8faeff77126…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.7] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:2d2b8998d310…` to `sha256:a63c1ea3f6a3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.6] - 2026-10-16

### Changed

- **`gitlab/gitlab-ee:19.4.2-ee.0` moved to `gitlab/gitlab-ee:19.5.0-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.5] - 2026-10-13

### Changed

- **`gitlab/gitlab-ee:19.4.1-ee.0` moved to `gitlab/gitlab-ee:19.4.2-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.8.4] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.3] - 2026-10-07

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:ae69c452f483…` to `sha256:2d2b8998d310…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.2] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.1] - 2026-10-06

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:d74eeac9a635…` to `sha256:ae69c452f483…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.8.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.7.5] - 2026-09-25

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:f4c66b820c6f…` to `sha256:d74eeac9a635…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.4] - 2026-09-23

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.
- **`gitlab/gitlab-ee:19.4.0-ee.0` moved to `19.4.1-ee.0`.** GitLab publishes no
  release notes for a patch in this line, and the commit list is largely
  "Add latest changes from gitlab-org/security/gitlab@19-4-stable-ee" — security
  backports, which are disclosed later and by design carry no detail now. That
  is a reason to move, not to wait.

  Asked of the registry, the two images are identical in every field that
  changes behaviour: user, entrypoint, command, working directory, ports,
  volumes, healthcheck and the whole environment. Nothing in the contract
  between the container and this compose file moved.

- **`gitlab/gitlab-runner` stays at `ubuntu-v19.4.0`.** The `ubuntu-v19.4.1` tag
  is announced but not published — the registry answers 404 for it. The runner
  is supported against a server of the same or newer minor, so 19.4.0 against
  19.4.1 is a supported pair, and the freshness check stays red until upstream
  pushes the tag. That red is upstream's to clear, not this repository's.

### Changed

- **`gitlab/gitlab-ee:19.4.0-ee.0` moved to `gitlab/gitlab-ee:19.4.1-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.7.3] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.2] - 2026-09-19

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:67f41722b7a8…` to `sha256:f4c66b820c6f…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.1] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.0] - 2026-09-18

### Changed

- **GitLab 19.4.** The runner moved to 19.4.0 first, on its own, which left it
  a minor ahead of the server it is meant to track. This moves the server to
  match, and the two are pinned in lockstep again.

  **First boot runs GitLab's database migrations, and they are not reversible.**
  That is the whole of the disruption, and it is why this is a minor here and
  not a patch. Take the backup this template's own `gitlab-backup.sh` produces
  before pulling it on a live deployment.

  What was checked rather than assumed: GitLab's required upgrade stops for 19
  are 19.2, 19.5, 19.8 and 19.11, so 19.3 to 19.4 is a direct hop with no
  intermediate stop. GitLab 19.x requires PostgreSQL 17, minimum and maximum,
  and this template pins `postgres:17`. The upstream review could not read
  release notes for the range, because GitLab does not publish them to GitHub,
  and said so rather than guessing; the deploy job brought the previous release
  up first on the volumes this one upgrades, ran the migrations, answered
  through Traefik and produced a backup before this landed.

### Changed

- **`gitlab/gitlab-runner:ubuntu-v19.3.2` moved to `gitlab/gitlab-runner:ubuntu-v19.4.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.7] - 2026-09-13

### Fixed

- **v1.6.6 announced GitLab 19.3.2 and shipped 19.3.1.** Its commit touched
  `CHANGELOG.md` and nothing else. Fleet triage builds the substitution from the
  version the freshness check reports, which is `19.3.1`, while the image tag is
  `19.3.1-ee.0`, so it matched nothing. The lines after that loop ran anyway:
  the report claimed a bump, the changelog announced one, the CI gate passed
  because nothing had changed, and the release went out.

  This release actually moves the pin to `19.3.2-ee.0`, and triage will no
  longer write a changelog entry or cut a release for a bump that edited no
  file. Nobody who upgraded to v1.6.6 got a different GitLab than v1.6.5; they
  get 19.3.2 here.

## [1.6.6] - 2026-09-13

### Changed

- **`gitlab/gitlab-ee:19.3.1-ee.0` moved to `gitlab/gitlab-ee:19.3.2-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.5] - 2026-09-12

### Changed

- **`gitlab/gitlab-ee:19.3.1-ee.0` moved to `gitlab/gitlab-ee:19.3.2-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.4] - 2026-09-12

### Changed

- **`gitlab/gitlab-ee:19.3.1-ee.0` moved to `gitlab/gitlab-ee:19.3.2-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.3] - 2026-09-11

### Changed

- **`gitlab/gitlab-ee:19.3.1-ee.0` moved to `gitlab/gitlab-ee:19.3.2-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.2] - 2026-09-11

### Changed

- **`gitlab/gitlab-runner:ubuntu-v19.3.1` moved to `gitlab/gitlab-runner:ubuntu-v19.3.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`gitlab/gitlab-ee:19.3.1-ee.0` moved to `gitlab/gitlab-ee:19.3.2-ee.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.1] - 2026-09-07

### Changed

- **`update.sh` names any new required variable before it moves.** An update can add a required variable; `docker compose up` used to stop on it after the checkout, with the tree already on the new tag. The script now lists the variables that appeared in `.env.example` since your version and refuses, before anything has moved, when a required one is not in your `.env`. Names only, never values.

aves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Added

- **`gitlab-backup.sh`**: a cron-ready host script around the tool that
  actually knows GitLab: `gitlab-backup create STRATEGY=copy` (repos,
  database, uploads, registry, ...), copied out to `GITLAB_BACKUPS_PATH`
  (default `./backups`), plus a `tar.gz` of `/etc/gitlab`: `gitlab.rb`
  and `gitlab-secrets.json`, without which the backup cannot be
  decrypted. Every step logs `OK` or `FAILED`; files older than
  `GITLAB_BACKUP_PRUNE_DAYS` (default 7) are pruned. The README carries
  the timer line and the restore procedure.
- CI runs the script against the fresh instance and checks that both
  archives are readable and the config archive carries the secrets.

## [1.2.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.1.0] - 2026-09-02

### Added

- **`update.sh`**: unattended updates to the newest tagged release,
  and nothing else: a tag is cut only after CI has booted the pinned
  images and passed the smoke tests, so "update to the latest tag" means
  "update to a combination a machine has already run". It refuses to
  cross a major version on its own (`--allow-major` after reading the
  notes), refuses a checkout with local modifications, and supports
  `--dry-run`. Put it on a cron timer for hands-off minor/patch updates.

## [1.0.0] - 2026-08-31

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Security

- **GitLab bumped 17.7.2-ee → 19.3.1-ee** and PostgreSQL 14 → 17
  (GitLab 19.x requires PostgreSQL 17). ❗ Existing deployments cannot jump
  straight to these versions. See the release notes for the mandatory
  GitLab upgrade path and the database migration.
- **Traefik bumped 3.2 → 3.7**: Traefik 3.2's Docker client cannot talk
  to Docker Engine 29 (provider retry loop, silent 404s on current hosts).
- **All four images pinned by `tag@sha256:digest`.**
- **Credentials untracked from git.** The tracked `.env` carried
  generated-looking database and SMTP passwords published on GitHub:
  rotate them if your deployment reused them. `.env` is now gitignored and
  compose fails fast when required values are unset.

### Changed

- **Image pins live in the compose file as interpolation defaults**
  (`x-images` block): `git pull` alone delivers the tested version
  combination; `.env` carries only secrets, hostnames, and deliberate
  overrides.
- **SMTP is disabled by default** (`GITLAB_SMTP_ENABLED=false`); it was
  previously hardcoded on and required SMTP credentials to exist.
- README rebuilt to the fleet evaluator-first structure.

### Added

- **Deployment Verification workflow**: actionlint; Trivy scans of all
  four pinned images; weekly `check-pin-freshness` (digest drift + GitLab
  and Traefik release lag); deploy-and-test that boots the full stack
  with ephemeral credentials, waits through GitLab's first-boot
  reconfigure and database migrations, and requires the sign-in page to
  answer 200 through Traefik.

[Unreleased]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.11...HEAD
[1.9.11]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.10...v1.9.11
[1.9.10]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.9...v1.9.10
[1.9.9]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.8...v1.9.9
[1.9.8]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.7...v1.9.8
[1.9.7]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.6...v1.9.7
[1.9.6]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.5...v1.9.6
[1.9.5]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.4...v1.9.5
[1.9.4]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.3...v1.9.4
[1.9.3]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.2...v1.9.3
[1.9.2]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.1...v1.9.2
[1.9.1]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.27...v1.9.0
[1.8.27]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.26...v1.8.27
[1.8.26]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.25...v1.8.26
[1.8.25]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.24...v1.8.25
[1.8.24]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.23...v1.8.24
[1.8.23]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.22...v1.8.23
[1.8.22]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.21...v1.8.22
[1.8.21]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.20...v1.8.21
[1.8.20]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.19...v1.8.20
[1.8.19]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.18...v1.8.19
[1.8.18]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.17...v1.8.18
[1.8.17]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.16...v1.8.17
[1.8.16]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.15...v1.8.16
[1.8.15]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.14...v1.8.15
[1.8.14]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.13...v1.8.14
[1.8.13]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.12...v1.8.13
[1.8.12]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.11...v1.8.12
[1.8.11]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.10...v1.8.11
[1.8.10]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.9...v1.8.10
[1.8.9]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.8...v1.8.9
[1.8.8]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.7...v1.8.8
[1.8.7]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.6...v1.8.7
[1.8.6]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.5...v1.8.6
[1.8.5]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.7.5...v1.8.0
[1.7.5]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.7.4...v1.7.5
[1.7.4]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.7.3...v1.7.4
[1.7.3]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.6.7...v1.7.0
[1.6.7]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/releases/tag/v1.6.7
[1.6.6]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.6.5...v1.6.6
[1.6.5]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/gitlab-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
