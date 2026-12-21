# Agent monteur vidéo — connaissances, recherches et méthodes

Base de connaissances de l'agent monteur vidéo d'Alex (AGO Alex), et documentation des films produits. But : qu'une nouvelle IA qui lit ce dépôt devienne experte en montage vidéo et puisse reprendre les films au même niveau.

## Ce que contient ce dépôt (à venir)

- `BASE-AGENT-MONTEUR-COMPLET.md` : toute la base en un seul fichier, 124 volumes, dans l'ordre.
- `INDEX.md` : table des 124 volumes (titre, contenu, source principale).
- `VOLUMES/` : chaque volume séparé, de `00-CORE.md` à `124-LES-VRAIES-CARTES-DU-FILM.md`.
- `SCRIPTS/` : les 75 contrôleurs Python `check-*.py`, `run-controles.py`, et 3 outils (`clips-candidats.py`, `cout-video-ia.py`, `retention-map.py`).
- `TESTS/` : cas de test des contrôleurs.
- `PLANS/` : plans de production en cours (`iles-fantomes.md`, `monteur.md`).
- `FILMS/` : fiche de chaque film (sujet, format, lien, sources, crédits, versions).

## Comment lire la base

1. Lire `LIRE-MOI.md` puis `INDEX.md`.
2. Pour un sujet précis, ouvrir le volume correspondant dans `VOLUMES/`.
3. Pour un usage par une IA, charger `BASE-AGENT-MONTEUR-COMPLET.md` en entier.

## Les films

- **Les îles qui n'existent pas** (15 min, 30 i/s, 1920x1080) : documentaire sur 11 îles fantômes (Sandy Island, Bermeja, Aurora, Thompson, Pepys, Hy-Brasil, New South Greenland, Crockerland, Sannikov, Dougherty, récif Maria Theresa). Lien : https://iles-qui-n-existent-pas-m0dpod.freebuff.site/
- **Récap Heavenly Demon** (15 min, récap manhwa, en refonte complète à partir de zéro, vraies planches créditées).

## Règles de qualité tenues par cette base

- Qualité Arte ou meilleure : mouvement réel dans le plan, rythme irrégulier, son habité, sobriété.
- Jamais de visuel qui « pue l'IA » : vraies cartes anciennes, images satellite, graphiques officiels crédités ; palette sobre d'une ou deux couleurs ; skill Impeccable sur tout code visuel.
- Vérification image par image de chaque plan.
- Faits vérifiés sur sources primaires ; crédits partout.
- 30 i/s, 1920x1080, -14 LUFS, crête <= -1 dBTP.

## Contenu et licences

Textes et méthodes : Alex AGO. Les documents cités (cartes, images, musiques) gardent leurs licences d'origine, rappelées dans chaque volume et dans les crédits des films.
