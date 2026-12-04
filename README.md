# Animasi Explainer

Skill Codex dalam Bahasa Melayu untuk merancang dan menghasilkan video explainer animasi menggunakan ilustrasi raster seperti PNG, JPEG atau WebP.

## Kandungan

- `SKILL.md` — arahan aliran kerja untuk skrip, aset raster, rig watak, animasi, audio, semakan dan render.
- `references/panduan-produksi.md` — panduan produksi terperinci untuk watak, shot, masa, grafik dan bunyi.
- `agents/openai.yaml` — metadata paparan skill.

## Pasang dalam Codex

Salin folder `animasi-explainer` ke direktori skill Codex:

```bash
mkdir -p ~/.codex/skills/animasi-explainer
cp SKILL.md ~/.codex/skills/animasi-explainer/SKILL.md
cp -R references agents ~/.codex/skills/animasi-explainer/
```

Kemudian panggil `$animasi-explainer` apabila meminta Codex merancang, menganimasikan atau merender video explainer.

## Format visual

Skill ini menggunakan visual raster. Jika input visual diberi dalam format lain, eksport atau tukarkannya kepada PNG, JPEG atau WebP sebelum animasi. Pergerakan dan komposisi dibina menggunakan kod.
