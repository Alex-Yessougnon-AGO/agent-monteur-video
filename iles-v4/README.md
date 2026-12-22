# Les îles qui n'existent pas — version 4

Documentaire français, 15 min 03 s (903,3 s), 243 plans uniques, 30 i/s constant, 1920×1080.
Onze îles fantômes : Sandy Island, Bermeja, Aurora, Thompson, Pepys, Hy-Brasil, New South Greenland, Crockerland, Sannikov, Dougherty, récif Maria Theresa.

## Lien du film
**https://iles-qui-n-existent-pas-m0dpod.freebuff.site/** — page de lecture publique, flux HLS 720p / 480p (hls.js), sous-titres SRT/VTT, poster, crédits, métadonnées.

## Ce que contient ce dossier
- `RAPPORT.md` : rapport final v4 (ménage, voix, musique, caméra, image, vérification, contrôles, limites).
- `verification_plans_1-122.tsv` et `verification_plans_123-243.tsv` : fiche des 243 plans (chapitre, début, durée, type, mouvement, source, licence, définition, netteté, couleur, saturation, texte lisible, défaut, inspecté), en deux parties à cause de la limite de taille de l'API ; la version en un seul fichier est `verification_plans.tsv` (57 313 o) dans le dossier Dropbox du film.
- `README.md` : ce fichier.

## Matière
- 197 documents réels (cartes anciennes du domaine public, cartes de l'Amirauté, archives et photos Wikimedia Commons), 39 extraits Mixkit 1080p, 7 graphiques de données codés. Aucune image générée par IA.
- Voix : `fr-FR-YvesNeural`, débit +8 % (124 Hz, 2 026 mots, 619,6 s de parole).
- Musique : 5 pistes Scott Buckley, CC BY 4.0 (`scottbuckley.com.au`), crédit mot pour mot sur la page et au générique.
- Habillage sobre : encre `#111C24`, papier `#E6E7E3`, rouge mat `#B24A36`. Graphiques (grammaire Arte) : mer `#0748A6`, aplat `#B9990C`, alerte `#B70007`, panneau `#465A6F`, liseré `#8DE9F3`.

## Contrôles passés (master 1080p du 22/12/2026)
| Contrôle | Résultat |
|---|---|
| `check-master.sh` 1080p et 720p | 12/12 PASS chacun : 30/1, 27 099 images = 903,300 s × 30, AAC 48 kHz, −14,0 LUFS, true peak −1,2 dBTP |
| `check-subs-v4.py` | 14/14 PASS : 259 blocs, 12,00–18,00 car/s, recalage −20 ms (max 20 ms), VTT = SRT |
| `check-livraison-v4.py` | 18/18 PASS : H.264 High, BT.709, faststart, 0 atome `elst`, LRA 6,6 LU, HLS 226 segments par qualité |
| `check-texte-v4.py` | 31/31 PASS (8 contrôles par carton) |
| `check-pacing-v4.sh` | 21/21 PASS : p10 1,75 s, p90 6,15 s, CV 0,392, vitesses caméra bornées, gel d'image 0,00 s, 242/242 changements visibles |
| `v2_qc.py` | 12/12 PASS |
| `check-mobile-mix.py` | 5/5 PASS |
| `impeccable detect` (page) | 0 anti-motif |
| Vérification des plans | 243/243 images 1920×1080 inspectées, 8 planches de contrôle (180 vignettes) |
| Lecture navigateur (hls.js, 390×844) | lecture OK, chapitre cliqué → saut à 368,9 s, console vide |

## Limites connues
Voix au-dessus du lit : médiane 20,6 dB (cible 17–20), p10 15,1 dB. 0,5 s entre chapeaux musicaux au lieu de 2 s. C1 (ouverture, 20 s) ne contient que 2 documents, tous deux en 2,5D. 33 plans courts (< 3 s) en push/pull à 1,2–3,0 % d'amplitude. Plan 86 (brume) doux par nature. Détail dans `RAPPORT.md`.

## Livrables hors dépôt
- `out/master_1080p.mp4` (2 594,7 Mo, SHA-256 `7aa171ec…c7be`) et `out/master_720p.mp4` (703,9 Mo) sur la machine de production.
- Dossier Dropbox `/Films/iles-qui-n-existent-pas/v4/` : `RAPPORT.md`, `verification_plans.tsv` (et le master 720p si le dépôt a abouti).
- Archives `out/archive/master_*_v4.mp4` (liens durs), `site/`, `deploy/`, `work/v4/` (rapports et journaux de contrôle).
