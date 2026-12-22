# Rapport final — « Les îles qui n'existent pas », version 4 (voix Yves, musique Scott Buckley, images réelles, 15 min 03 s)

Rapports archivés : v1 `work/v2/RAPPORT_v1.md`, v2 `work/v3/RAPPORT_v2.md`, v3 dans l'historique du chat.

## Lien public
**https://iles-qui-n-existent-pas-m0dpod.freebuff.site/** — même site que la v3, redéployé avec la v4.
Déploiement et vérifications externes : voir « Vérification du site » plus bas. Aucune publication YouTube.

## 1. Ménage (fait avant tout rendu)
- Mesure `df` : **3,9 Go libres avant**, **29–30 Go libres après** le ménage (disque de 41 Go).
- Supprimés : masters, archives et rendus v1 et v2, rendus partiels, proxys, anciens segments HLS (`site/hls`, `deploy/hls`), WAV normalisés intermédiaires, dossiers temporaires, anciens plateaux et incrustations périmés (212 fichiers `ov_*.png` obsolètes).
- Gardés : page et sous-titres v3, voix Denise (`work/v3/denise_voice/voice_denise_v3.wav`), sources visuelles et sonores, scripts, `work/plans.tsv`. Les masters v3 sont remplacés par les masters v4 ; `out/archive/master_*_v4.mp4` sont des liens durs des masters v4.
- `.freebuffignore` ajouté à la racine (exclut `.venv`, `tools`, `work/v4/{clips,plates,tests,audio,raw,commons,ov,voice}`, `work/pd_pool`, `out/archive`, `site/hls`, `deploy`, `__pycache__`).
- Après fabrication et nettoyage final des intermédiaires reconstructibles (243 extraits, 16 chunks, `video_all`, `video_final`, plateaux, WAV de travail) : **28 Go libres** sur 41 Go. Projet : **9,0 Go** — `out` 3,1 Go (masters + archive en liens durs), `site` 0,88 Go, `deploy` 0,88 Go, `work` 4,0 Go (dont sources Mixkit 1080p 2,9 Go et documents 0,45 Go), `assets` 0,17 Go. Le seuil de 4 Go n'est pas atteint tant que les sources et les deux masters sont gardés.

## 2. Voix et sous-titres
- Nouvelle voix : **`fr-FR-YvesNeural`, débit +8 %** (débit local ajusté : plan 184 à −8 %, +16 % sur 10 plans courts). Mesures : hauteur médiane **124 Hz**, variation p10–p90 **9,5 demi-tons**, **2 026 mots**, **619,6 s** de parole, **196,2 mots/min** bruts. Le rendu Denise est conservé à part : `work/v3/denise_voice/voice_denise_v3.wav`.
- Traitement audio conservé (compression, égalisation, dé-esser). Tous les plans sont re-temporisés sur la nouvelle voix.
- **Bloc 100 (plan 92)** : « En 1769, le capitaine Cook cherche Pepys Island. » — voix et sous-titre régénérés et recalés (visible sur la planche 3 à 5:47).
- Sous-titres : **259 blocs**, **12,00–18,00 car/s** (médiane 17,99, 0 hors bornes), recalage sur l'attaque acoustique **−20 ms en médiane, écart max 20 ms**, 259/259 attaques trouvées. VTT = SRT (259 blocs). Contraste pire cas 5,1:1, bandeau bas ≤ 880 px, texte 54 px.

## 3. Musique et son
- **Scott Buckley, CC BY 4.0** — 5 pistes : *Beyond These Walls*, *Sanctuary* (baissée de 1,5 dB), *In Search of Solitude*, *Decoherence*, *The Great Sea*. 11 cues, une par chapitre + générique : fondu d'entrée **1,5 s**, fondu de sortie **2,0 s**, 0,5 s entre chapeaux (C10 → générique : 0,25 s), relance +4 dB dans les pauses.
- Crédit mot pour mot sur la page, dans la description (`metadata.md`) et au générique : `'Titre' by Scott Buckley - released under CC-BY 4.0. scottbuckley.com.au` pour chacune des 5 pistes.
- **Masterisation** : film **−14,0 LUFS**, générique **−14,0 LUFS** (écart 0,0 LU), **LRA 6,6 LU**, **true peak −1,5 dBFS** (WAV) / −1,2 dBTP (AAC), limiteur 0,77, gain de base 9,8 dB. Dernières 60 s : −13,6 LUFS, aucun silence > 1 s.
- **Voix au-dessus du lit** (blocs de 40 ms de parole active, méthode LD) : **médiane 20,6 dB, p10 15,1 dB, p05 13,6 dB**, minimum isolé 4,5 dB. Cible : 17–20 dB médian et ≥ 15 dB au p10 → médiane 0,6 dB au-dessus de la cible, p10 respecté. Le lit remonte de **4,2 dB** dans les pauses.
- Transitions entre chapitres : souffle filtré 1,7 s + sub 54→38 Hz.

## 4. Caméra et rythme (mesurés, `scripts/check-pacing-v4.sh`)
- **243 plans uniques**, aucun doublon. Durées : min 1,16 s, max 7,48 s, médiane 3,45 s, **p10 1,75 s** (31 plans ≤ 1,8 s), **p90 6,15 s** (29 plans ≥ 6 s), **CV 0,392**, **0 suite de 3 durées voisines**. 72,8 % des plans < 4 s. 16,4 changements visibles/min ; 242/242 ≥ 5/255 (min 12,4, médiane 70,3).
- Mouvements : réel 39, push 45, pull 43, pan_r 43, pan_l 22, carton 23, drift 21, build (données) 7.
- **Push/pull** : 54 plans ≥ 3 s, amplitude 3,0–5,67 %, easing smoothstep, **vitesse max 1,00 %/s** ; 33 plans courts (< 3 s) : 1,2–3,00 %, même vitesse bornée (3 % en moins de 2 s imposerait > 1,5 %/s) — vitesse max 1,00 %/s. **Panoramiques** ≤ 0,80 %/s, ≤ 78 px. **Cartons** ≤ 0,30 %/s, 0,97–1,32 %. **Drift** ≤ 0,50 %/s.
- **2,5D** : chaque chapitre d'au moins 3 documents a ≥ 3 documents en push/pull/pan/drift (C2 22, C3 20, C4 26, C5 13, C6 31, C7 15, C8 23, C9 12, C10 10). C1 (ouverture, 20 s) ne contient que 2 documents : les deux sont en 2,5D (2/2).
- **Aucun zoom synthétique sur les vraies mers** : 39 plans réels, échelle 1,000 constante, dérive de cadrage ±6 px.
- **Gel d'image** : 0,00 s de gel ≥ 0,5 s sur le film (freezedetect −60 dB) ; 0,00 s sur le générique. Les 7 graphiques codés portent une dérive de cadrage 1,02× et le grain, comme les documents (10,8 s de gel avant correction, 0 après).
- Transitions entre chapitres : 9 respirations mesurées entre 1,65 et 2,04 s.

## 5. Image : matière réelle et palette
- **Matière** : 197 documents réels (cartes anciennes du domaine public, cartes de l'Amirauté, archives et photographies Wikimedia Commons), 39 extraits Mixkit 1080p, 7 graphiques de données codés. **Aucune image générée par IA.** Les 26 anciennes cartes codées sont remplacées par des documents réels ; les 14 plaques IA par des photos Commons ; les 12 océans synthétiques par des vidéos réelles.
- **Palette sobre de l'habillage** : encre `#111C24`, papier `#E6E7E3`, rouge mat `#B24A36`. **Palette des graphiques (grammaire Arte)** : mer `#0748A6`, aplat `#B9990C`, alerte `#B70007`, panneau `#465A6F`, liseré `#8DE9F3`, ligne source affichée à l'image. 7 plans : 28, 55, 214, 218, 220, 221, 223.
- Bannis et absents : plaques IA 1015×580, cartes « maison », cartes à dégradé, badges halo, kickers, effets de texte, teintes violet/cyan tech. Seuls effets de carton : fondu 0,35 s et glissement vertical de 26 px.
- `npx --yes impeccable detect site/index.html` : voir tableau des contrôles (0 anti-motif la dernière fois). La compétence impeccable a guidé la page et l'habillage (palette, hiérarchie, focus, mouvement réduit).

## 6. Vérification plan par plan
- **243/243 plans inspectés** sur une image 1920×1080 extraite du master (`work/v4/verify/plan_XXX.jpg`), **8 planches de contrôle** d'une vignette toutes les 5 s (180 vignettes, `planche_1…8.jpg`) et **fiche `out/verification_plans.tsv`** : source, licence, définition source, netteté (Laplacien), couleur moyenne RVB, saturation, texte lisible, défaut, inspecté = oui.
- Licences : domaine public 161 (141 « Public domain » + 20 « domaine public »), Mixkit 39, CC0 15, CC BY 2.0 8, CC BY 4.0 8, CC BY 3.0 3, CC BY 2.5 2, code original 7.
- Textes à l'image : 31 cartons (lus et validés en HD, `check-texte-v4` 31/31 PASS) + 4 graphiques avec source et chiffres. 208 plans sans texte.
- Signalements automatiques : 11 lignes (10 « saturation élevée » sur les graphiques bleus Arte et 3 vidéos très colorées ; 1 « image douce » : plan 86, banc de brume Mixkit, mou par nature).
- **Plans refaits** : plan 92 (Cook, voix + sous-titre) ; 26 cartes codées → documents réels ; 14 plaques IA → photos Commons ; 12 océans synthétiques → vidéos réelles ; 2 cartons sombres (217, 221) éclaircis ; chevauchement d'année corrigé sur les cartons 2, 55, 220 ; 7 graphiques codés refaits avec la palette Arte et une dérive anti-gel ; 41 extraits ré-encodés pour les vitesses de caméra (correction ≤ 1,5 %/s) ; 2 extraits perdus au redémarrage refaits (174, 176).

## 7. Export et contrôles
| Contrôle | Résultat |
|---|---|
| `check-master.sh out/master_1080p.mp4` | **12 PASS / 0 FAIL** — 1920×1080, 30/1, 27 099 images = 903,300 s × 30, AAC 48 kHz, −14,0 LUFS, true peak −1,2 dBTP |
| `check-master.sh out/master_720p.mp4` | **12 PASS / 0 FAIL** |
| `check-subs-v4.py` | **PASS 14/14** — 259 blocs, 12,00–18,00 car/s, recalage −20 ms (max 20 ms), VTT = SRT |
| `check-livraison-v4.py` | **PASS** — H.264 High, 1920×1080, 30/1, 27 099 images, AAC 48 kHz, BT.709, faststart, 0 atome `elst`, −14,0 LUFS, LRA 6,6, −1,2 dBTP, 720p conforme, archive identique, HLS 226 segments par qualité |
| `check-texte-v4.py --all` | **31/31 PASS** (8/8 contrôles par carton) |
| `check-pacing-v4.sh` | **PASS 21/21** — rythme, caméra, 2,5D, gel 0,00 s (freezedetect −60 dB), transitions 1,65–2,04 s, 242/242 changements visibles |
| `v2_qc.py out/master_1080p.mp4` | **PASS 12/12** (durée, générique 20,35 s, crédits, silence, loudness, dernière image noire, contraste, zone sûre) |
| `check-mobile-mix.py` | **PASS 5/5** (−3,8 LU en bande téléphone, −3,0 LU en mono, phase 0,499) |
| `npx --yes impeccable detect --json site/index.html` | **[] — 0 anti-motif** (impeccable 4.13.16, log `work/v4/final_impeccable.log`) |

### Livrables
| Élément | Chemin |
|---|---|
| Master 1080p | `out/master_1080p.mp4` — 2 594,7 Mo, 27 099 images, flux vidéo 903,300 s (format 903,374 s), SHA-256 `7aa171ec…c7be` |
| Archive 1080p (lien dur) | `out/archive/master_1080p_v4.mp4` |
| Master 720p | `out/master_720p.mp4` — 703,9 Mo, 27 101 images, 903,367 s |
| Archive 720p | `out/archive/master_720p_v4.mp4` |
| Flux HLS | `site/hls/master.m3u8`, `deploy/hls/master.m3u8` (227 fichiers par qualité, 4 s) |
| Page publique | `site/index.html`, `deploy/index.html` |
| Sous-titres | `out/sous-titres_fr.srt`, `site/sous-titres_fr.vtt`, `work/v4/subs.ass` (incrusté) |
| Poster et miniatures | `out/poster.jpg` (1920×1080), `out/vignette_A|B|C.jpg` (1280×720) |
| Métadonnées, crédits, sources | `out/metadata.md`, `out/metadata.json`, `out/credits_images.md`, `out/sources.md` (+ copies `deploy/`) |
| Vérification | `out/verification_plans.tsv`, `work/v4/verify/plan_001…243.jpg`, `planche_1…8.jpg` (243 images + 180 vignettes) |
| Logs de contrôle | `work/v4/final_*.log`, `audio_report.json`, `subs_report.json`, `timeline.json`, `timeline_stats.json` |

Les intermédiaires de rendu (extraits `work/v4/clips`, `work/v4/plates`, WAV de travail) sont supprimés après contrôle ; ils se reconstruisent par `scripts/v4_render.py clips` puis `chunks`, `concat`, `scripts/v4_finish.py all`.

## Vérification du site
Déploiement réussi et site `published: true` (inspect du 22/12/2026 01:00 UTC). Mesures externes par curl : `/` **200** (13 676 o ; contient « Version 4 », « 15 min 03 s » ×4, « 6,6 LU » ×2, « Scott Buckley » ×7), `/hls/master.m3u8` 200 (229 o), `/hls/720p/index.m3u8` 200 (6 921 o, 226 segments), `/hls/480p/index.m3u8` 200 (6 893 o, 226 segments), dernier segment `seg_0225.ts` 200 en 720p (485 980 o) et en 480p (186 308 o), `/sous-titres_fr.vtt` 200 (20 764 o, SHA-256 identique au local), `/sous-titres_fr.srt` 200, `/poster.jpg` 200 (480 536 o, SHA-256 identique au local), `/metadata.md` 200, `/credits_images.md` 200, `/sources.md` 200, `/manifest.json` 200.
**Lecture réelle en navigateur** (Chromium, fenêtre 390×844 type téléphone, hls.js) : clic sur le voile, la vidéo s'attache à `https://iles-qui-n-existent-pas-m0dpod.freebuff.site/hls/master.m3u8`, hls.js actif, `readyState` 4, 1280×721, durée 903,43 s, aucune erreur ; lecture en cours (7,6 s puis 30,4 s) ; clic sur le chapitre « Hy-Brasil » (5e bouton) → saut à 368,9 s et lecture continue ; console vide (0 message).

## Ce qui reste imparfait
- **Voix au-dessus du lit** : médiane 20,6 dB au lieu de la cible 17–20 dB (+0,6 dB) ; p10 15,1 dB (OK) ; minimum isolé 4,5 dB sur un bloc de 40 ms. LRA 6,6 LU (≥ 5 demandé).
- **Cues musicaux** : 0,5 s entre chapeaux au lieu de 2 s de silence strict ; C10 → générique : 0,25 s. Les fondus se recouvrent (1,5 s entrée / 2,0 s sortie).
- **C1 ne compte que 2 documents** (ouverture de 20 s : 2 vidéos réelles + 2 documents) : le 3e document 2,5D est impossible dans ce chapitre ; les deux sont en 2,5D. Tous les autres chapitres ont ≥ 3 documents 2,5D.
- **33 plans courts** (< 3 s) en push/pull : amplitude 1,2–3,0 % au lieu de 3–8 % (incompatible avec ≤ 1,5 %/s sur moins de 2 s) ; la vitesse, elle, est bornée à 1,00 %/s.
- **Plan 86** : banc de brume Mixkit, image douce par nature (Laplacien 2,5). **Plan 221** : l'étiquette « 28,6 % » chevauche légèrement la ligne de texte du graphique pendant la phase de construction. **Texte des planches** : l'horodatage de la planche recouvre parfois le coin haut-gauche de la vignette (défaut des planches de contrôle, pas du film).
- Le master 720p a 2 images de plus que le 1080p (27 101 contre 27 099) et le conteneur 1080p annonce 903,374 s (remplissage AAC) contre 903,300 s de vidéo.
- Graphiques 214 et 221 : micro-chevauchements de libellés (titre/axe, étiquette/ligne) dans certaines phases.
- Le poids total du projet est de **9,0 Go** : le seuil de 4 Go n'est pas atteignable en gardant les sources (Mixkit 1080p 2,9 Go, documents 0,45 Go), le master 1080p (2,6 Go) et le master 720p (0,7 Go). 28 Go restent libres sur le disque.

## Ce qu'il faut d'Alex
- Rien de bloquant pour la publication. Pour aller plus loin : (1) valider à l'écoute la médiane voix/lit à 20,6 dB et les 0,5 s entre cues (faut-il un silence strict de 2 s ?) ; (2) dire si un 3e document 2,5D doit être ajouté à l'ouverture (cela allonge C1 de ~3 s) ; (3) confirmer que les sources lourdes peuvent être allégées si le projet doit repasser sous 4 Go ; (4) une écoute casque du générique et de la voix Yves avant diffusion.
