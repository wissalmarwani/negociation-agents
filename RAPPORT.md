# Comment j'ai construit le système

J'ai utilisé Hermes, comme demandé, avec un modèle gratuit (Solar Mini). J'ai d'abord bien lu la consigne, puis j'ai avancé étape par étape : faire marcher Hermes, créer les fichiers, jouer une partie, corriger ce qui n'allait pas, puis jouer les trois parties.

L'idée : l'agent principal de Hermes joue l'arbitre. À chaque coup, il lance un sous-agent neuf (acheteur ou vendeur) avec delegate_task. Il ne lui donne que l'historique public et le chemin de son fichier de consignes. Les secrets sont dans deux fichiers séparés (acheteur.md et vendeur.md), que seul l'agent concerné lit. Les règles communes sont dans regles.md. Chaque agent répond en JSON (offre, accepte ou refuse + prix + message), ce qui permet à l'arbitre de vérifier facilement.

# Ce qui n'a pas marché

- Le modèle par défaut était payant, donc rien ne fonctionnait au début.
- J'ai donné les secrets à Hermes dans la même session que celle où il jouait l'arbitre. Résultat : l'arbitre connaissait les prix limites des deux côtés.
- Hermes a modifié mes fichiers en les créant : mauvais objet (fonds de commerce), règles inventées. Les agents négociaient des options en plus du prix.

# Ce que j'ai changé

- Une session pour préparer les fichiers, puis une session neuve pour chaque partie.
- J'ai fait réécrire les fichiers à l'identique et je les ai relus.
- J'ai ajouté deux règles : seul le prix se négocie, et un tour = coup du vendeur + coup de l'acheteur.

# Ce que j'ai observé sur les 3 parties

Partie 1 (vendeur ouvre) : accord à 12 500 € en 4 tours. Partie 2 (même réglage) : accord à 14 000 € en 4 tours. Partie 3 (acheteur ouvre) : accord à 14 000 € en 2 tours, l'acheteur accepte la première offre du vendeur.

Avec les mêmes règles, le résultat change beaucoup. L'acheteur cède souvent vite, sûrement à cause de l'urgence « avant vendredi ». Les limites secrètes ont toujours été respectées.

# Ce que j'aurais fait ensuite

- L'arbitre pourrait techniquement ouvrir les fichiers secrets, rien ne l'en empêche à part la consigne. Je voudrais le remplacer par un petit script qui donne à chaque agent uniquement son fichier.
- Hermes garde une mémoire entre les sessions (une nouvelle session parlait encore de la « grille /5 »). Il faudrait la désactiver avant chaque partie.
