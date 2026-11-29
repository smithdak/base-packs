# Release engineering checklist

- Semantic version bumped across package manifest, default compatibility range, README, and CHANGELOG
- Cross-platform CI, lint, unit/integration tests, and generated-surface drift checks green
- `base doctor` and `base log --verify` clean with no unverified or failing gate artifacts
- Annotated release tag created on reviewed default branch commit and artifact checksums verified
- Downstream package taps/registries and documentation showcase updated and verified live
