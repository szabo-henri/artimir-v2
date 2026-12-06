# Comment contribuer

Quelques règles simples pour travailler à quatre sans se marcher dessus.

## La règle d'or

On ne travaille **jamais directement sur `main`**. `main` doit toujours marcher.

## Le cycle de travail

1. Récupérer la dernière version :
   ```bash
   git switch main
   git pull
   ```
2. Créer une branche pour sa tâche :
   ```bash
   git switch -c henri/ecran-accueil
   ```
   Nom de branche : `prénom/sujet-court`, en minuscules, avec des tirets.
3. Travailler, puis enregistrer souvent :
   ```bash
   git add .
   git commit -m "Ajoute l'écran d'accueil"
   ```
4. Envoyer sa branche sur GitHub :
   ```bash
   git push -u origin henri/ecran-accueil
   ```
5. Sur GitHub, ouvrir une **Pull Request** vers `main`, et demander à un coéquipier de la relire.
6. Une fois relue et validée, on la fusionne (bouton « Merge »), puis on supprime la branche.

## Les messages de commit

- En français, au présent, qui commencent par un verbe : « Ajoute… », « Corrige… », « Modifie… ».
- Une idée par commit. « Ajoute la détection du pouce » plutôt que « trucs ».

## À ne jamais mettre dans le dépôt

- **Les clés API et mots de passe.** Ils vont dans un fichier `.env`, qui est ignoré par git. Si une clé part sur GitHub par erreur, prévenez tout de suite pour la changer.
- Les gros fichiers (vidéos, modèles 3D lourds, exports). On les met sur le drive partagé et on met le lien dans `docs/`.
- Les photos de visiteurs.

## Les décisions

Quand l'équipe tranche un choix (matériel, langage, protocole…), on l'écrit dans `docs/decisions/` avec la date, le choix et pourquoi. Ça évite de rediscuter la même chose dans trois semaines.

## En cas de conflit

Pas de panique. Ne forcez rien (`git push --force` est interdit sur `main`). Demandez à quelqu'un de l'équipe, ou ouvrez une issue sur GitHub.
