# UMD/hansen/global_forest_change_2024_v1_12 — Campos clave
- `treecover2000` (0–100 %)
- `lossyear` (1=2001 ... 24=2024)
- `gain` (2000–2012)

### Consejos
- Aplique máscara por `treecover2000 >= umbral`.
- Use `tileScale` en `reduceRegion` para AOIs grandes.
- Con `reduceRegions` puede resumir por polígonos administrativos.
