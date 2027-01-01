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

## Logique algorithmique générale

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

## Création du tableau

```mermaid
flowchart TD
    A([Début]) --> B[Définir SIZE à 16]
    B --> C[Créer le tableau grid de SIZE × SIZE]
    C --> D([Fin])
```

## Initialisation du tableau

```mermaid
flowchart TD
    A([Début]) --> B[Tableau]
    B --> C["{0}"]
    C --> D([Fin])
```

## Placement aléatoire des mines

```mermaid
flowchart TD
    A([Début]) --> B{"Nombre de mines < 40 ?"}
    B -->|Oui| C[Placement aléatoire d'une mine]
    C --> D[Actualisation des cases adjacentes]
    D --> B
    B -->|Non| E([Fin])
```

## Calcul des mines adjacentes

```mermaid
flowchart TD
    A([Début]) --> B[Récupérer les coordonnées de la mine en paramètres]
    B --> C[Définir le périmètre : -1, 0, +1]
    C --> D[Parcourir le périmètre avec deux boucles for]
    D --> E{Coordonnées comprises entre 0 et 15 ?}
    E -->|Oui| F{Case différente de 13 ?}
    F -->|Oui| G[Ajouter 1 à la valeur de la case]
    F -->|Non| H{Périmètre terminé ?}
    E -->|Non| H
    G --> H
    H -->|Non| D
    H -->|Oui| I([Fin])
```

## Structure des cases

```mermaid
flowchart TD
    A[Case] --> B[Contenu réel]
    A --> C[État]

    B --> D[0 : Case vide]
    B --> E[1 à 8 : Mines adjacentes]
    B --> F[13 : Mine]

    C --> G[0 : Cachée]
    C --> H[15 : Drapeau]
    C --> I[20 : Révélée]
```

## Vérification des coordonnées

```mermaid
flowchart TD
    A([Début]) --> B[Récupérer les coordonnées]
    B --> C{X et Y compris entre 0 et 15 ?}
    C -->|Oui| D([Coordonnées autorisées])
    C -->|Non| E([Coordonnées refusées])
    style D fill:#278044,color:#fff
    style E fill:#a83232,color:#fff
```

## Clic gauche

```mermaid
flowchart TD
    A([Clic gauche]) --> B{État égal à 0 ?}
    B -->|Non| C[Ne rien modifier]
    B -->|Oui| D[Modifier état : 0 devient 20]
    D --> E{Contenu réel ?}
    E -->|13| F([Défaite])
    E -->|0| G[Appeler la fonction de propagation]
    E -->|1 à 8| H[Révélation individuelle]
    C --> I([Fin])
    G --> I
    H --> I
    style F fill:#a83232,color:#fff
```

## Clic droit

```mermaid
flowchart TD
    A([Clic droit]) --> B{État de la case ?}

    B -->|Cachée| C{Nombre de drapeaux placés inférieur à 40 ?}
    B -->|Révélée| D[Ne rien modifier]
    B -->|Drapeau| E[Retirer le drapeau]

    C -->|Oui| F[Placer le drapeau]
    C -->|Non| D

    F --> G[Diminuer le compteur de drapeaux disponibles de 1]
    E --> H[Augmenter le compteur de drapeaux disponibles de 1]

    G --> I([Fin])
    H --> I
    D --> I
```

```mermaid

```
