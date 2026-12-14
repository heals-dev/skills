---
name: heals-deploy
description: Install and run a heals healer from its signed release, with Docker Compose on one host, Helm on Kubernetes, or the air-gapped bundle. Covers verifying the release, heals init, starting the healer and heals doctor. Use when installing, extending or checking a healer.
---

# Run a healer

Source of truth, read before acting (heals-dev/app at the release you
install):

- `README.md`, section Install: verifying images, `heals init`, `heals doctor`
- `deploy/compose/README.md`: one host
- `deploy/helm/heals/README.md`: Kubernetes
- `deploy/airgap/README.md`: no internet

Ask the user where it should run, show the plan, and get approval before
installing anything. Every path is the same three steps.

## 1. Verify the release

Pick the release tag (`v0.1.0` or later). Verify each image keyless against
the release workflow, and run it by the digest `cosign verify` printed,
never by a tag:

```sh
tag=v0.1.0
id=https://github.com/heals-dev/app/.github/workflows/release-images.yml@refs/tags/$tag
cosign verify docker.io/milsiz/heals-healer:$tag --certificate-identity "$id" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

The chart verifies with `--new-bundle-format=false`. An air-gapped bundle
verifies with `cosign verify-blob --bundle` on the connected side, then
`sha256sum -c SHA256SUMS` inside. If any check fails, stop and tell the
user: never install around it.

## 2. heals init

`heals init` writes the whole configuration into one folder (CA,
certificates, keys, tokens, approvers, the healer's environment). It runs
from the healer image, which carries the CLI:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:$PWD" -w "$PWD" "$healer" \
  heals init --out heals --plan --json ...    # first: show the user the plan
```

Then the same command without `--plan --json`. Options that matter:
`--patient <name>` per service, `--sender <name>:<patients>` per alert
source, `--approver <name>`, and for Kubernetes `--k8s-namespace <ns>` and
`--k8s-patient <patient>:<namespace>[,...]`. Running it again in the same
folder adds to it and never overwrites a key.

The folder holds secrets. Never print a token, key or `healer.env`, never
commit the folder (init writes a `.gitignore`), and keep `ca/` with the
operator only.

## 3. Start it, as init's Next: lines say

`heals init` ends with `Next:` lines for the path it was set up for: the
`docker compose` command, or the `kubectl apply` and `helm install` lines
with the version, images and patients filled in. Run those, in that order,
with the user's approval. Start in assist mode (the default).

## 4. heals doctor

The last `Next:` line is the `heals doctor` command for that path (on
Kubernetes it runs inside the healer's pod). Run it, then again with
`--smoke --patient <patient>` once a probe that offers `smoke_noop` is
linked: a real no-op heal through the whole loop, about 40 seconds. The
install is done only when every line is `pass`, or a `skip` that says why.
Give the user the intent log head doctor prints, to keep elsewhere.

Then link the app's probe (heals-integrate) and prove a real fix
(heals-verify).
