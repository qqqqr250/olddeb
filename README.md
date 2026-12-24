# MOTH OS legacy URL mirror (formerly `olddeb`)

The project moved to **[qqqqr250/moth-os](https://github.com/qqqqr250/moth-os)**;
the website is <https://qqqqr250.github.io/moth-os/>.

This repository keeps the old URLs working:

- <https://qqqqr250.github.io/olddeb/> redirects to the MOTH OS site.
- <https://qqqqr250.github.io/olddeb/repo/> mirrors the signed MOTH OS apt
  repository, so OldDeb 12 systems with `/etc/apt/sources.list.d/olddeb.list`
  can run `sudo apt update && sudo apt upgrade` and receive the 13.0.0
  transitional `olddeb-repo` package, which switches apt to
  `/etc/apt/sources.list.d/moth.list` and the new repository URL.

`docs/repo/` is published from `scripts/make-packages.sh` and
`scripts/make-repo.sh` in [moth-os-build](https://github.com/qqqqr250/moth-os-build):
copy the generated `repo/` output here alongside `moth-os/docs/repo/`.
