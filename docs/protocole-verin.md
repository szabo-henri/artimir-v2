# Protocole entre la borne et le vérin (proposition, à valider avec Abdul)

Liaison USB série, messages texte, une commande par ligne.

| Borne → vérin | Effet |
|---|---|
| `HAUTEUR <mm>` | Monter ou descendre l'écran à cette hauteur |
| `STOP` | Arrêt immédiat du mouvement |
| `LED <couleur>` | Couleur de l'éclairage |
| `ETAT ?` | Demande l'état |

| Vérin → borne | Sens |
|---|---|
| `OK` | Commande reçue et faite |
| `MOUV` | En mouvement |
| `ERREUR AU` | Arrêt d'urgence enfoncé |

L'arrêt d'urgence physique coupe toujours le moteur, quoi que dise le logiciel.
