<!-- markdownlint-disable -->

# Hardening Report: rajatjindal--krew-release-bot/v0.0.51

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rajatjindal--krew-release-bot/v0.0.51** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action points runs.image at a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/rajatjindal/krew-release-bot:v0.0.50"`. Whoever controls that tag can push a different image under it, which is a supply-chain risk. Pin it to a digest instead, e.g. `docker://ghcr.io/rajatjindal/krew-release-bot@sha256:<digest> # v0.0.50`.

Locations:

- `action.yml:6`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1c3a8c7..a4c48d4 100644
--- a/action.yml
+++ b/action.yml
@@ -3,7 +3,7 @@ name: "krew-release-bot"
 description: "automatically opens PR for upstream krew-index repo when you publish new release of your awesome plugin"
 runs:
   using: "docker"
-  image: "docker://ghcr.io/rajatjindal/krew-release-bot:v0.0.50"
+  image: "docker://ghcr.io/rajatjindal/krew-release-bot:v0.0.50@sha256:6932be48286bacb7a7e45d375ded48a97e7edc36959cd693473b8d08730d62ba"
 inputs:
   workdir:
     description: "Working directory, defaults to env.GITHUB_WORKSPACE"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/rajatjindal/krew-release-bot:v0.0.50@sha256:6932be48286bacb7a7e45d375ded48a97e7edc36959cd693473b8d08730d62ba (docker:// scheme and tag kept inline), the same change as the previous harden.

