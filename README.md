## demineur rules

- Le Démineur contient une grille de cases cachées dans laquelle des mines sont placées aléatoirement.
- Chaque case sans mine contient un nombre de 0 à 8 indiquant le nombre de mines voisines, diagonales comprises.
- Révéler un 0 dévoile automatiquement ses voisines et propage la révélation à travers les autres 0 connectés.
- Le joueur peut placer des drapeaux pour signaler les mines suspectées.
- La partie est gagnée lorsque toutes les cases sans mine sont révélées, et perdue lorsqu'une mine est révélée.

## Logique du jeu

```mermaid
flowchart TD
    A[Sélectionner une case] --> B{La case contient-elle une mine ?}
    B -->|Oui| C([Défaite])
    B -->|Non| D{La case contient-elle un 0 ?}
    D -->|Oui| E[Révéler les zéros connectés et leurs cases voisines]
    D -->|Non| F[Afficher le nombre de mines voisines]
    E --> G{Toutes les cases sans mine sont-elles révélées ?}
    F --> G
    G -->|Oui| H([Victoire])
    G -->|Non| A

    style C fill:#a83232,color:#fff
    style H fill:#278044,color:#fff
```

## loguique code
