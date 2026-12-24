# Clair

Upstream's nightly build of [Clair](https://github.com/quay/clair) with one fix
that upstream has not merged yet, [claircore #2158][fix].

Without it Clair cannot scan an image that holds a CycloneDX document
(`*.cdx.json`) with no root component. The scan of the whole image fails, each time.
Some Python packages ship such a document, so apps in Python can be affected.
`check` scans one that is.

`ghcr.io/holos-run/clair` is tagged with the date of the build. The
[distro](https://github.com/holos-run/distro) pins it by digest.

**When this can go:** once a build of upstream's holds the fix, the distro can pin
upstream's image again, and this directory and its workflow can be deleted. `check
quay.io/projectquay/clair:nightly-<date>` says whether it does.

To move to a newer nightly build before that, change `BASE`, `CLAIR` and
`CLAIRCORE` in the `Dockerfile`.

[fix]: https://github.com/quay/claircore/pull/2158
