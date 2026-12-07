# Awakening adaptive playstyle (experimental)

Select **Awakening - Adaptive** in Playstyles after a fresh build, or download
`app/src/main/assets/pyla/playstyles/awakening_adaptive.pyla` and import it into an
existing installation. Existing installations preserve their extracted assets;
this change intentionally does not overwrite settings, selected strategies or
custom imports. The existing default is unchanged.

## Decision policy

- Separate the nearest detected threat from the native line-of-sight attack target.
- Adapt engagement spacing to the scaled catalog ranges. Unknown attack range
  disables attack requests.
- Gas takes precedence. A bounded seven-direction search checks known terrain in
  capture coordinates and refuses blocked or gas-facing paths. No random fallback.
- Follow a currently visible teammate if no opponent is observed; otherwise hold.
- Release a charged attack if its target is lost, the hold becomes invalid or
  the configured duration expires. Specials remain manual.
- The existing transactional script interpreter, freshness and Stop/Pause gates
  are unchanged. This is not an evasion or unattended-play feature.

## Verification

`PylaBoundedExecutionTest` covers parser/runtime compatibility of bundled
strategies plus six policy scenarios with synthetic callbacks (no observed goal,
all paths blocked, coordinate scaling, gas priority, unknown range, lost hold).
Run `./gradlew :app:testDebugUnitTest :app:lintDebug :app:assembleDebug`.

These tests are not live-game, device timing, recognition accuracy, or win-rate
evidence. The strategy is experimental; no performance gain or match outcome is
claimed. Respect game rules and use only where automation is permitted.
