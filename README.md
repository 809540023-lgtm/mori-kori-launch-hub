# MORI KORI / 森冰 AI OPC Project

This workspace was migrated from:

`/Users/agmini/Documents/Codex/2026-06-11/ai-agent-o-pc-30-ai`

## Project Entry Points

- `index.html` - public launch hub deployed to Render
- `outputs/mori_kori_project_index.md` - project index and navigation
- `outputs/mori_kori_full_ai_opc_master_plan.md` - master plan
- `outputs/MORI_KORI_森冰_AI_OPC_專案總覽.pptx` - presentation deck
- `outputs/mori_kori_shopify_product_import.csv` - Shopify product import CSV
- `outputs/mori_kori_video_assets/` - video, audio, storyboard, cover, and keyframe assets

## Storage Note

Project outputs are stored on the external drive:

- `/Volumes/ag/Codex/日本tea/outputs`

The local `outputs` path is a symlink to that external-drive folder, so future generated files written under `outputs/` will be saved there.

The full migrated output set includes the large generated preview-frame directories:

- `outputs/mori_kori_video_assets/preview_frames/`
- `outputs/mori_kori_video_assets/preview30_frames/`
- `outputs/mori_kori_video_assets/preview60_frames/`

## Deployment

The deployable site is a static Render service:

- `index.html`
- `styles.css`
- `public/`
- `render.yaml`

The `public/` folder contains the selected project documents, deck, CSV, key visuals, and final video files needed by the public launch hub. The large generated frame-export folders remain external-only and are intentionally not committed.
