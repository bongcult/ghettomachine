# Source snapshot and release provenance

This is a fresh publication of the current source tree under BongCult, not a rewritten version of earlier Git history. Existing third-party licenses and attribution, and the exact fm1-base submodule reference, are retained.

This source snapshot intentionally omits the previously compiled browser emulator distribution (`site/public/emu/`) and generated release manifest (`site/public/release.json`). The historical `release/config.json` records the earlier browser artifact and its exact source/build pins; those pins are historical evidence, not a claim that the older binaries were built from this snapshot. Do not serve the partial `site/public` folder or distribute binaries until rebuilding the emulator from the exact source and generating/verifying a matching release profile. The published hardware preview is also not part of this new source snapshot. Earlier release source and notices remain available with their original releases until replaced with equivalent corresponding-source access.

The source build, test, guide and release-verification tooling is retained. See README, MANUAL and PLAN for project documentation, and the root LICENSE and applicable third-party notices for licensing.
