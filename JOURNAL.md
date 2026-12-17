# Journal de bord

1. Hermes était réglé sur Opus 4.6 (payant) → « crédits Nous Portal épuisés ». Je n'ai rien payé : je suis passée sur Solar Mini (Free).
2. J'avais collé les consignes secrètes dans la session de l'arbitre → il citait 12 500 et 14 000. Solution : une session de préparation séparée, et une session neuve pour chaque partie.
3. À la création des fichiers, Hermes a supprimé `arbitre.md` (`rm -f`). J'ai gardé le prompt de l'arbitre en dehors de Hermes pour pouvoir le remettre.
4. Hermes a réécrit `regles.md` (fonds de commerce au lieu de la camionnette) et inventé des règles. C'est l'arbitre lui-même qui l'a signalé. J'ai renommé la partie en `partie0_test`.
5. Les agents ajoutaient des conditions (entretien de 3 mois) → j'ai ajouté « seul le prix se négocie » dans les règles et les consignes.
6. L'arbitre comptait chaque coup comme un tour → j'ai précisé « un tour = vendeur + acheteur ».
7. Les parties 1 et 2, avec la même configuration, ont donné des prix opposés (12 500 € contre 14 000 €). J'ai d'abord cru à une erreur, puis j'ai compris que le modèle n'est pas déterministe, et j'en ai fait une observation.
8. Pour vérifier qui sait quoi, j'ai ouvert les encadrés des sous-agents dans Hermes : chacun ne lit que son propre fichier.
9. Une session neuve parlait encore de « grille /5 » : Hermes a une mémoire persistante entre sessions. Ce point n'est pas résolu, je l'ai noté comme limite.
10. Partie 3 : `regles.md` dit que le vendeur ouvre, alors que ma consigne disait l'acheteur. L'arbitre a appliqué ma consigne et a signalé la contradiction. Pour changer une règle, il vaut mieux modifier `regles.md`.
