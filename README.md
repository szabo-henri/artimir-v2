# Artimir v2

Artimir est une borne de médiation muséale interactive : un grand écran vertical avec caméra, monté sur une structure en profilés alu et un vérin, posée sur un socle mobile. Le visiteur pilote l'écran avec des gestes de la main, découvre des œuvres et peut poser ses questions à un guide IA.

Projet de lycée, équipe : **Abdul** (socle, vérin, matériel), **Henri** (logiciel affiché par Artimir), **Gaspard**, **Pierre**.

La v2 repart de zéro, proprement. La v1 (vérin sur rails, trop lent) n'est pas reprise ici.

## Organisation du dépôt

| Dossier | Contenu | Thème du plan |
|---|---|---|
| `docs/` | Plan, décisions, protocoles, schémas | Transversal |
| `charte/` | Charte graphique : couleurs et polices en variables CSS, logos | 3 |
| `interface/session/` | Moteur de session : accueil, parcours, retour à l'attente | 2 |
| `interface/ecrans/` | Les écrans affichés (accueil, menu, œuvre, fin) | 3 |
| `vision/` | Caméra, détection de la main, gestes | 4 |
| `contenus/oeuvres/` | Textes, images et données des 5 œuvres | 5 |
| `interface/chat/` + `serveur-ia/` | Chat avec le guide IA (la clé API reste sur le serveur, jamais sur la borne) | 6 |
| `interface/voix/` | Voix, sous-titres, accessibilité | 7 |
| `interface/mascotte/` | La mascotte d'Artimir | 8 |
| `materiel/` | Vérin, socle, protocole série avec Abdul | 9 |
| `souvenir/` | Souvenir à emporter (QR code / NFC) | 10 |
| `tests/` | Tests et essais | T |
| `outils/` | Scripts utiles (lancement, installation) | — |

Le thème 1 (fondations) correspond au dépôt lui-même et à la configuration de la borne.

## Priorités

1. **P0, version minimale** : squelette à la souris, puis gestes, puis 1 œuvre avec l'IA, puis les 5 œuvres.
2. **P1** : voix, accessibilité, mascotte, liaison avec le vérin.
3. **P2** : souvenir QR / NFC et finitions.

Le plan complet est dans [`docs/plan-logiciel.md`](docs/plan-logiciel.md). Le suivi des tâches se fait sur Notion.

## Pour participer

Lis [`CONTRIBUER.md`](CONTRIBUER.md) avant ton premier commit. C'est court.
