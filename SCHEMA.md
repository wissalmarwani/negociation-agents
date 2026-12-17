# Schéma : qui parle à qui, qui sait quoi

```mermaid
flowchart TB
    U["Moi (utilisatrice)<br/>lance la partie"] --> A
    A["ARBITRE (agent principal Hermes)<br/>sait : regles.md + historique public<br/>ne lit PAS les fichiers secrets"]
    A -- "historique public + chemin de acheteur.md" --> B
    B -- "coup JSON" --> A
    A -- "historique public + chemin de vendeur.md" --> V
    V -- "coup JSON" --> A
    B["ACHETEUR (sous-agent neuf à chaque coup)<br/>sait : historique public<br/>+ budget max 14 000 €<br/>+ besoin avant vendredi"]
    V["VENDEUR (sous-agent neuf à chaque coup)<br/>sait : historique public<br/>+ prix minimum 12 500 €<br/>+ veut vendre vite"]
    A --> F["parties/partieN.md<br/>compte rendu"]
```

- L'acheteur et le vendeur ne se parlent **jamais directement** : tout passe par l'arbitre.
- Chaque sous-agent repart de zéro à chaque coup ; sa seule mémoire est l'historique public transmis par l'arbitre.
- Les chiffres secrets n'existent que dans `acheteur.md` et `vendeur.md`.
