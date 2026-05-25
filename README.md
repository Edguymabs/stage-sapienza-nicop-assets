# Stage Sapienza 2025 — Assets visuels NiCoP

Micrographies MEB, rapports d'analyse `analyse_meb.py` et graphiques de cinétique du stage de Quentin Mabrouk au LIMS (Sapienza Università di Roma, été 2025) sur les dépôts électroless NiCoP.

**Page Notion consolidée** : [Stage Sapienza 2025 — Dépôts NiCoP](https://www.notion.so/36b09892016281c9a7b1d05f759a1060)

## Structure

- `sem/{50-50,60-40,70-30,80-20}/` — micrographies MEB en coupe transversale par ratio Ni:Co (JPEG 85% qualité, normalisées 8-bit depuis TIF 16-bit natif)
  - `general_*.jpg` — vues d'ensemble du dépôt
  - `full_coating_*.jpg` — full coating (interface résine + dépôt + substrat visible)
  - `defects_*.jpg` — défauts caractéristiques (bulles internes, résidus de sablage, artefacts d'enrobage)
  - `interface_*.jpg` — interface substrat acier / dépôt NiCoP
  - `*_meas.jpg` — clichés annotés avec mesures
- `reports/` — rapports d'analyse PNG générés par `analyse_meb.py` (visualisation du masque rouge segmentation sur la micrographie + résultats numériques)
- `kinetics/` — graphique de cinétique de dépôt (gain de masse mg/cm² vs temps)

## Source des micrographies

Acquises au MEB du LIMS (Sapienza, Rome) sur échantillons enrobés en résine époxy, polis et métallisés Au par sputter coating. Quatre ratios molaires Ni²⁺:Co²⁺ étudiés : **80:20, 70:30, 60:40, 50:50**.

## Algorithme de segmentation

Script Python ouvert dans le rapport — segmentation par double seuillage (luminosité + densité locale via box blur 11×11) avec UI matplotlib interactive. Code complet dans la page Notion (§ 7.5).
