# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. If Dxcufgb's Debug Recorder isn't installed, or isn't recording, nothing changes. Recordings never contain names, text, image paths or URLs.

**Snapshot**

- **Drawing state:** `canvasReady`, `rendering`, `tickerRunning`
- **Ringed tokens:** `ringedTokens`, `ringedTokensOwnRing`, `ringedTokensAutoRing`, `ringedTokensSkippedHidden`
- **Layers:** `layers`, `layersByDesign` (design id → count), `bandLayers`, `filteredLayers`
- **Particles:** `emitters`, `emittersByDesign`, `emitterPool`, `particlesAlive`, `emittersSaturated`, `emitMax`, `spriteSwarms`, `sprites`, `shaderProgramsCached`
- **Textures:** `texturesLoaded`, `texturesLoading`, `texturesFailed`, `textureSheetsFailed`, `textureGroups`
- **Other:** `autoRingSystemSupported`, `partnerToolsFolded`, `partnerModules` (module ids), `configWindowOpen`, `savedEffects`
- **Errors:** `errors` = `{counts, last}`, with the codes `textures`, `textureSheet`, `customImages`, `import`, `export`

**Breadcrumbs:** `ring.build`, `ring.remove`, `ring.customImageFailed`, `rings.refreshAll`, `canvas.tearDown`, `textures.failed`, `ring.set`, `ring.clear`, `actorRing.set`, `actorRing.clear`, `preset.save`, `app.open`, `app.apply`, `transfer.import`, `transfer.importFailed`, `transfer.export`, `transfer.exportFailed`

`ring.build` fires on every ring rebuild, so loading a scene with many tokens gives a burst of breadcrumbs.
