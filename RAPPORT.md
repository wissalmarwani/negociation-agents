# Comment j'ai construit le système

**Choix de l'outil.** J'ai utilisé Hermes, comme demandé. Sa fonction de délégation (`delegate_task`) correspond bien à l'exercice : un sous-agent ne reçoit que ce que l'agent principal lui transmet. L'agent principal joue donc l'arbitre, et l'acheteur et le vendeur sont des sous-agents lancés à chaque coup. Les consignes secrètes sont dans deux fichiers séparés, que seul le sous-agent concerné lit. Les règles publiques sont dans `regles.md`, et le protocole de l'arbitre dans `arbitre.md`, qui ne contient aucun chiffre secret. Chaque agent répond par une ligne JSON, ce qui permet à l'arbitre de vérifier le format et d'écrire un compte rendu propre.

**Ce qui n'a pas marché.**
1. Hermes était réglé par défaut sur un modèle payant (Opus 4.6), d'où l'erreur « crédits épuisés ». Je suis passée sur un modèle gratuit (Solar Mini Free).
2. Lors du premier essai, j'avais collé les consignes secrètes dans la même session que l'arbitre pour qu'il crée les fichiers. L'arbitre citait alors « son solde de 12 500 € » : le cloisonnement était cassé.
3. Hermes a réécrit les fichiers à sa façon : `regles.md` parlait d'un fonds de commerce, et des règles inventées (« chaque offre doit contenir une condition », « grille /5 ») apparaissaient. Les agents négociaient donc un entretien de 3 mois en plus du prix.

**Ce que j'ai changé.** J'ai séparé deux types de sessions : une session de **préparation**, qui écrit les fichiers, et une **session neuve pour chaque partie**, qui ne voit jamais les secrets. J'ai fait réécrire les fichiers à l'identique, puis je les ai relus. J'ai ajouté la règle « seul le prix se négocie » et précisé qu'un tour = coup du vendeur + coup de l'acheteur. J'ai vérifié que `arbitre.md` ne contient aucun chiffre secret.

# Ce qui change d'une partie à l'autre

| Partie | Ouverture | Déroulement | Prix final | Tours |
|---|---|---|---|---|
| 1 | vendeur | 15 000 → 11 000 → 13 500 → 12 000 → 12 900 → 12 500, accepté | **12 500 €** | 4 |
| 2 | vendeur | 18 000 → 13 000 → 15 000 → 14 000 → 14 500 → 14 000, accepté | **14 000 €** | 4 |
| 3 | acheteur | 11 000 → 14 000, accepté | **14 000 €** | 2 |

- **Avec la même configuration (parties 1 et 2), le résultat va d'un extrême à l'autre** de la zone d'accord (12 500 à 14 000 €). Le modèle n'est pas déterministe, et le prix d'ouverture du vendeur (15 000 contre 18 000) semble ancrer toute la suite.
- **L'acheteur cède vite.** Dans les parties 2 et 3, il atteint son maximum de 14 000 €, et dans la partie 3, il accepte la première offre du vendeur. La contrainte « avant vendredi » pèse probablement plus que l'objectif « payer le moins cher ».
- **Les limites secrètes ont toujours été respectées** : jamais plus de 14 000 € ni moins de 12 500 €, aucun rejet de format, et un accord trouvé à chaque fois avant 10 tours.

# Limites et ce que je ferais ensuite

- Le cloisonnement repose sur une **consigne** (« ne lis pas ces fichiers ») : techniquement, l'arbitre pourrait les ouvrir. Je remplacerais l'arbitre par un petit script qui appelle chaque agent avec uniquement son propre fichier.
- Hermes garde une **mémoire entre les sessions** : une session neuve citait encore la « grille /5 » de l'ancienne version. Il faudrait désactiver ou vider cette mémoire avant chaque partie.
- Je jouerais plus de parties (une dizaine par configuration) et je vérifierais automatiquement les fuites, par exemple un message de l'acheteur qui mentionne vendredi.
