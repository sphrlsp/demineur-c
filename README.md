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

## Logique algo

```mermaid
flowchart TD
    A([Start]) --> B[Création du tableau 16 × 16]
    B --> C[Initialisation des cases]
    C --> D[Placement aléatoire des mines]
    D --> E[Calcul du nombre de mines adjacentes]
    E --> F[Attendre une action]

    F --> G{Type d'action ?}
    G -->|Clic souris| H[Récupérer les coordonnées de la case]
    H --> I{La case est-elle déjà révélée ?}

    I -->|Oui| J[Ne rien modifier]
    J --> F
    I -->|Non| K{Type de clic ?}

    K -->|Gauche| L{Un drapeau est-il présent ?}
    L -->|Oui| J
    L -->|Non| M[Révéler la case]

    M --> N{La case contient-elle une mine ?}
    N -->|Oui| O([Défaite])
    N -->|Non| P{La valeur est-elle égale à 0 ?}

    P -->|Oui| Q[Révéler les zéros connectés et leurs voisins]
    P -->|Non| R[Récupérer le nombre de mines adjacentes]

    Q --> S{Reste-t-il des cases sans mine à révéler ?}
    R --> S
    S -->|Oui| F
    S -->|Non| T([Victoire])

    K -->|Droit| U{Un drapeau est-il présent ?}
    U -->|Oui| V[Retirer le drapeau]
    U -->|Non| W[Placer un drapeau]
    V --> F
    W --> F

    G -->|Restart| X[Réinitialiser la partie]
    O -->|Restart| X
    T -->|Restart| X

    X --> Y[Cacher toutes les cases]
    Y --> Z[Supprimer les drapeaux et les anciennes mines]
    Z --> D

    style O fill:#a83232,color:#fff
    style T fill:#278044,color:#fff
```

```mermaid
flowchart TD
    A([Début]) --> B[Définir SIZE à 16]
    B --> C[Créer le tableau grid de SIZE × SIZE]
    C --> D([Fin])
```

```mermaid

```

```mermaid
flowchart TD
    A([Début]) --> B[Tableau]
    B --> C["{0}"]
    C --> D([Fin])
```

```mermaid
flowchart TD
    A([Début]) --> B{"Nombre de mines < 40 ?"}
    B -->|Oui| C[Placement aléatoire des mines]
    C --> B
    B -->|Non| D([Fin])
```
