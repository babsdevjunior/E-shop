# ElectroShop

Site vitrine d'électroménager, réalisé en HTML et CSS.

## Lancer le projet

Ouvre le fichier `index.html` dans ton navigateur. Rien à installer.

## Répartition du travail

- **Fallou Niang** : `index.html` (structure de la page)
- **Babacar Seck** : `style.css` (couleurs, mise en page)

## Contrat des classes CSS

**Fallou Niang** utilise ces noms dans le HTML, **Babacar Seck** les utilise dans le CSS.

### Classes globales

| Classe | Rôle |
|---|---|
| `.btn` | Bouton noir principal |
| `.light-btn` | Bouton blanc à bordure grise |
| `.card` | Carte blanche avec ombre légère |
| `.badge` | Petite étiquette arrondie (promo, best-seller...) |
| `.tag` | Étiquette grise de catégorie |
| `.subtitle` | Texte gris sous un titre de section |

### Header

| Classe | Rôle |
|---|---|
| `.header` | Barre de navigation (fixed) |
| `.nav` | Conteneur flex du menu |
| `.logo-container` | Logo + nom de la boutique |
| `.logo-box` | Carré noir avec « ES » |
| `.logo-text` | Nom et slogan |
| `.nav-links` | Liste des liens du menu |

### Hero

| Classe | Rôle |
|---|---|
| `.hero` | Section d'accueil avec fond dégradé |
| `.hero-text` | Titre et texte à gauche |
| `.hero-buttons` | Conteneur des deux boutons |
| `.promo-card` | Carte de promo à droite |
| `.promo-image` | Zone de l'image de la promo |
| `.stats` | Grille 2 colonnes des indicateurs |
| `.stat` | Un indicateur (-20%, 48h...) |

### Catégories

| Classe | Rôle |
|---|---|
| `.categories` | Section complète |
| `.cat-grid` | Grille des catégories |
| `.cat-image` | Zone de l'image de la catégorie |

### Produits

| Classe | Rôle |
|---|---|
| `.produits` | Section complète |
| `.product-grid` | Grille des produits |
| `.product-card` | Une carte produit |
| `.product-image` | Zone de l'image du produit |
| `.product-footer` | Ligne prix + bouton |
| `.price` | Prix en gras |

### Pourquoi nous

| Classe | Rôle |
|---|---|
| `.pourquoi` | Section complète |
| `.why-grid` | Grille des 3 avantages |
| `.why-card` | Un avantage |
| `.why-icon` | Pastille de l'icône |

### Contact

| Classe | Rôle |
|---|---|
| `.contact` | Section complète |
| `.contact-grid` | Grille infos + formulaire |
| `.contact-form` | Le formulaire |
| `.form-message` | Message sous le formulaire |

### Footer

| Classe | Rôle |
|---|---|
| `.footer` | Pied de page |


## Bibliothèque d'icônes

Font Awesome, chargé dans le `<head>` de `index.html` :

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.3.1/css/all.css" integrity="sha512-x9WwyMYBnlXMNQ6kQ/Lyzu1NqIhLQKL5Oq6xByfXuRj7s9CskyCbLv/1IjqzJmXwFXWr0ov6jBV7Qbc0hh9nHg==" crossorigin="anonymous" referrerpolicy="no-referrer">
```
| Élément | Classe conteneur | Icône Font Awesome |
|---|---|---|
| Livraison rapide | `.why-icon` | `fa-truck` |
| Garantie & SAV | `.why-icon` | `fa-shield-halved` |
| Paiement sécurisé | `.why-icon` | `fa-lock` |
| Telephone | `.contact-icon` | `fa-phone` |
| Localisation | `.contact-icon` | `fa-location-dot` |
| E-mail | `.contact-icon` | `fa-envelope` |

## Types de police
`Inter` chargé dans le `<head>` de `index.html` :  
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&display=swap" rel="stylesheet">
```

## Règles d'équipe

- Les ID (`#accueil`, `#produits`, `#contact`) servent uniquement aux liens du menu.
- Messages de commit : `feat:`, `fix:`, `docs:`, `style:`, `chore:`.
- Aucun push direct sur `main` ou `develop` : passer par une Pull Request.

## Les préfixe pour les commit

- `feat:` une fonctionnalité visible sur le site.  
- `fix:` une correction de bug ou d'affichage.  
- `style:` une modification d'apparence seulement.  
- `docs:` une modification du README (au cas où on décide de changer le nom d'une class par exemple) ou de commentaires.  
- `chore:` la mise en place de l'architecture.  

## Les palettes de couleur

| Nom | Valeur | Rôle | 
| --- | --- | --- |
| Gris très clair | #f5f6f8 | Fond des sections |
| Blanche | #FFF | Fond des cartes |
| Noir | #000 | Couleur des titres et du bouton principal |
| Gris | #666 | Couleur des descriptions |
| Blanche + Bleu clair | #ffffff -> #eef2ff | Dégradé de la section hero |
|Gris clair | #ddd | Bordure des cartes et des inputs |

## Procédé pour la création des branches

`1.` Créer un dépot github (public)  
`2.` Cloner le projet via la commande `git clone lien_du_depot`  
`3.` Ajouter le fichier README.md  
`4.` Créer les branches
- Créer la branche `develop` à partir de `main` 
```html
git switch -c develop  
git push -u origin develop
```

- Créer la branche `babs` à partir de `develop`
```html
git switch -c babs 
git push -u origin babs
```

- Revenir sur `develop` pour créer la branche `fallou` à partir de `develop`
```html
git switch develop
git switch -c fallou 
git push -u origin fallou
```

## Procédé pour sécuriser les branches

`1.` Ouvrir Github  
`2.` Entrer dans le dépot crée  
`3.` Aller dans `Setting`  
`4.` Aller dans `Branches`  
`5.` Cliquer sur `Add branch Rulesets`  
`6.` Nommer la règle  
`7.` Mettre `Enforcement status` à  `Active`  
`8.` Cliquer sur `Add bypass` et cocher `Repository admin`  
`9.` Cliquer sur `Add target` et choisir `include default branch` pour la branche `main`  
`10.` Cliquer sur `Add target` et choisir `include by pattern` et mettre le nom de la branche `develop`  
`11.` Cocher la case `Restrict updates`  
`12.` Cocher la case `Restrict deletions`  
`13.` Cocher la case `Require a pull request before merging`  
`14.` Cocher la case `Block force pushes`  
`15.` Appuyer sur `Create`  