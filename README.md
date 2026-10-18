# PS5 Interposer — Realtek / Panasonic (HDMI)

Carte interposer pour la réparation du port HDMI de la PS5 (puce Realtek /
Panasonic) — fichiers Gerber prêts pour JLCPCB.

## Contenu (`gerbers/`)
- `F_Cu`, `B_Cu` — cuivre avant/arrière
- `F_Mask`, `B_Mask` — vernis épargne avant/arrière
- `F_Silkscreen` — sérigraphie avant
- `F_Paste`, `B_Paste` — pâte à braser
- `Edge_Cuts` — contour de la carte
- `PTH-drl` — perçages traversants
- `job.gbrjob` — manifeste du job

## Commande JLCPCB
Téléverse le contenu de `gerbers/` (ou le zip d'origine) directement sur
jlcpcb.com — les couches sont déjà nommées selon la convention KiCad.

Source du design : BgaTech-Brazil (GitHub).
