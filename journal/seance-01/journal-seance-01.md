# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | ETU003156 |
| **Nom et prénom** | RAKOTONIAINA Andomalala Erica |
| **Date** | 22/12/26 |
| **Durée réelle** | 4h 30 |
| **Dépôt public** | https://github.com/ando-malala/m1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☒ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☒ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☒ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☒ | ☐ | ☐ |
| Tests responsive | ☐ | ☒ | ☐ | ☐ |

---

## 2. Journal des étapes

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
| 11:45 | 1 | Trous de la page liste remplis | 0 erreur signalée | — |
| 11:58 | 2 | Parties manquantes du formulaire complétées | 1 avertissement : les titres doivent commencer par une balise `<h1>` | Remplacé le titre `<h2>` par `<h1>` |
| 12:04 | 3 | Début de la mise en forme avec Bootstrap | 1 erreur signalé,script placé entre `<head>` et `<body>` | Déplacé le script avant `</body>`
| 13:46 | 4 | Captures de `liste.html` et `formulaire.html` à 360, 768 et 1280 px présentes dans `journal/seance-01/captures/` | Resultat attendu non compris |  |
| 14:10 | 5 | Page `detail.html` réalisée avec un lien retour, une carte d'équipement, un bouton « Emprunter » et l'historique des prêts | Il fallait relier les actions aux pages liste et formulaire | Liens configurés vers `liste.html` et `formulaire.html` |
| 14:56 | 6 | Défi A commencé : ajout de `data-bs-theme` sur `<html>` et d'un bouton avec JavaScript pour basculer entre clair et sombre | La navigation gardait un fond clair à cause de `bg-light`; le résultat complet n'a pas encore été confirmé dans le navigateur | Remplacé `bg-light` par `bg-body-tertiary` |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : `meta viewport` indique au navigateur d'adapter la largeur de la page à la largeur de l'écran. `thead` regroupe les en-têtes du tableau et `tbody` regroupe ses lignes de données; cette séparation rend la structure plus claire.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : `id` identifie un élément dans la page et permet notamment de relier un `label` à un champ. `name` est le nom de la donnée envoyée avec le formulaire. En PHP, on récupère la valeur grâce à `name`.

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : Avec `navbar-expand-lg`, le menu est replié sous le breakpoint `lg` et s'affiche déplié à partir de 992 px. La classe `navbar-expand-lg` commande ce seuil.

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

Les parties 1 et 2 ont été réalisées sans échange avec une IA.

### Échange n° 1

- **Partie / niveau** : parties 3 et 5, niveau 2
- **Essai seul avant le prompt** (durée, résultat) : environ 30 minutes de recherche et d'essais pour comprendre les principes de Bootstrap et commencer la mise en forme.
- **Prompt envoyé** : demandes d'explications et d'étapes pour utiliser Bootstrap afin de mettre en forme la barre de navigation et le tableau, puis construire la page détail.
- **Réponse retenue** (résumé) : utiliser les classes et composants Bootstrap adaptés à chaque élément : les classes `navbar` pour la navigation, les classes `table` pour le tableau et une `card` pour présenter les détails d'un équipement.
- **Réponse rejetée ou modifiée**, avec la raison : certaines propositions ajoutaient du CSS personnalisé. Je les ai écartées, car la consigne demande d'utiliser Bootstrap sans CSS personnalisé pour cette partie.
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : relecture des pages HTML concernées et vérification des classes utilisées; le rendu est à confirmer dans le navigateur.
- **Apprentissage** (une phrase, avec vos mots) : Bootstrap fonctionne avec des classes prêtes à l'emploi qu'on ajoute aux balises HTML pour appliquer rapidement une mise en forme cohérente.

### Échange n° 2

- **Partie / niveau** : partie 6, défi A, niveau 3
- **Essai seul avant le prompt** (durée, résultat) : 20 minutes, j'ai reussi a inverser les couleurs des ecritures or on demande le changement du theme.
- **Prompt envoyé** : « Pour le défi A, explique comment ajouter un bouton qui bascule le thème clair et sombre avec Bootstrap 5.3 et JavaScript, et explique le rôle du code. »
- **Réponse retenue** (résumé) : l'attribut `data-bs-theme` peut être placé sur la balise `<html>` pour définir le thème Bootstrap de toute la page. Une fonction JavaScript réagit au clic sur le bouton, lit le thème actuel, le remplace par l'autre thème, puis actualise le texte du bouton.
- **Réponse rejetée ou modifiée**, avec la raison : après vérification du fichier, j'ai retenu qu'il fallait aussi remplacer `bg-light` sur la navigation par une classe qui suit le thème, afin que sa couleur change avec le reste de la page.
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : code relu dans `detail.html`; le basculement doit être vérifié dans le navigateur en cliquant plusieurs fois sur le bouton.
- **Apprentissage** (une phrase, avec vos mots) : `data-bs-theme` indique à Bootstrap quel jeu de couleurs utiliser, et JavaScript permet de changer cette valeur au clic sans recharger la page.


---

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| Avertissement du validateur : le titre du formulaire commençait par `<h2>` | Le titre de premier niveau de la page était absent; la hiérarchie des titres commençait au niveau 2 | Remplacé le titre `<h2>` par `<h1>` | Vérifier que la page possède un titre principal `<h1>` avant les titres de niveau inférieur |
| Erreur HTML : script placé entre `<head>` et `<body>` | Le script Bootstrap était en dehors de `<head>` et du `<body>` | Déplacé le script avant `</body>` | Placer les scripts JavaScript en bas du `<body>` quand ils doivent s'exécuter après le contenu de la page |
| Le fond de la navigation ne changeait pas avec le thème sombre | La classe `bg-light` imposait un fond clair | Remplacé `bg-light` par `bg-body-tertiary` | Choisir des classes Bootstrap compatibles avec le thème lorsqu'on utilise `data-bs-theme` |

---

## 5. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) : A, thème sombre
- **Démarche suivie** : ajout des attribut du theme de la page html => recuperation de cette attribut via js => a chaque click du boutton verifier la valeur de l'attribut actuel et changer a son oppose.
- **Résultat** (captures dans `journal/seance-01/captures/`) : à compléter après vérification du basculement clair/sombre dans le navigateur
- **Limites constatées** :

Le défi A utilise l'attribut `data-bs-theme` de Bootstrap 5.3 et un bouton JavaScript pour passer du thème clair au thème sombre.

---

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> `header` contient l'en-tête; `nav` regroupe les liens de navigation; `main` contient le contenu principal; `footer` contient le pied de page.

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> `for` sur le `label` correspond à l'`id` du champ. Cliquer sur le texte du label place le focus dans le champ et l'association aide les technologies d'assistance.

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> À 500 px, les colonnes s'empilent et chacune prend toute la largeur. À 900 px, chacune prend la moitié de la ligne.

**4. Différence entre `container` et `container-fluid`**

> `container` a une largeur maximale qui varie selon les breakpoints et centre le contenu; `container-fluid` occupe toute la largeur disponible.

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> À sélecteurs et importance égaux, la règle chargée en dernier l'emporte. Comme `style.css` est chargé après Bootstrap, sa règle gagne dans ce cas; spécificité et `!important` peuvent changer la priorité.

**6. Intérêt et coût d'un framework CSS**

> Un framework CSS fournit des composants et des styles réutilisables, ce qui accélère la mise en page et aide à garder une apparence cohérente. Il ajoute du poids et des conventions à apprendre, et peut limiter ou compliquer certaines personnalisations.

---

## 7. Bilan

- **Une notion maintenant claire** : la logique des breakpoints de la grille (`col-md-6` signifie « à partir de 768 px »).
- **Une notion encore floue** : la responsivite demande dans le TP
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :
- **Part du travail assistée par l'IA** (estimation en %) : 55
- **Question à poser en début de séance 2** : Pouvez-vous mieux preciser les resultats attendu visuelement des TP autre que les objectifs meme du TP?

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☒ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☒ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☒ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☒ | ☐ | ☐ |
| Tests responsive | ☐ | ☒ | ☐ | ☐ |

---

