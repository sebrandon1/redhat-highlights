# Work Highlights - 2026-12

A reverse-chronological log of significant engineering accomplishments for December 2026.

---

## 2026-12-02: Cluster tests caught a data-loss race - [vsno](https://github.com/sebrandon1/vsno)

Added contract tests against real Kubernetes and OpenShift clusters, exposing a race that silently dropped concurrent state writes on production paths. Fixed the lost update and shipped v0.3.0 with verified binaries. [PR #194](https://github.com/sebrandon1/vsno/pull/194) · [v0.3.0](https://github.com/sebrandon1/vsno/releases/tag/v0.3.0)
