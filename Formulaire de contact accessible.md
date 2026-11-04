# Projet 3 — Formulaire de contact accessible

Dans notre formulaire figurera:
* Nom et prénom
* Adresse e-mail
* Numéro de téléphone
* Sujet du message
* Message
* Bouton Envoyer.
## Le fichier html
Aprés avoir énuméré le contenu du fichier,j’ai créé dans le dossier de visual studio code ,un fichier ppe3.html et un fichier ppe3.css puis,je les ai lié avec la balise link.
### Les balises et attributs html utilisés
j’ai écris le code html avec les balises de base(doctype html,head,body) et  avec les balises necessaire telque:
* header
* label for
* input
* legend
* form
* fieldset
* textarea
* button
* footer
* main
Et pour la validation html,j’ai utilisé les attributs suivants:
* ``required``	Oblige l'utilisateur à remplir le champ.
* ``type="email"``	Vérifie le format général de l'adresse e-mail.
* ``type="tel"``	Indique qu'il s'agit d'un numéro de téléphone.
* ``pattern``	Définit un format de saisie précis.




![image](https://hackmd.io/_uploads/rk7JetdpGe.png)

Aprés avoir sauvegarder le code je suis aller sur exploreur puis j’ai verifié sur Edge si elle s’affiche sur le web ce qui est le cas.
![image](https://hackmd.io/_uploads/H1v_dvdaMx.png)
![image](https://hackmd.io/_uploads/HkOFdvdaGl.png)
## Le fichier css
Maintenant,je vais mettre en place le code dans le fichie avec les propriétés suivantes:

### Les propriétés CSS utilisées

| Propriété          | Fonction                        |
| ------------------ | ------------------------------- |
| `background-color` | Définit la couleur de fond.     |
| `color`            | Définit la couleur du texte.    |
| `font-family`      | Définit la police d'écriture.   |
| `font-size`        | Définit la taille du texte.     |
| `margin`           | Définit les marges extérieures. |
| `padding`          | Définit les espaces intérieurs. |
| `border`           | Définit les bordures.           |
| `border-radius`    | Permet d'arrondir les coins.    |
| `text-align`       | Permet d'aligner le texte.      |

### Utilisation de Flexbox

J'ai utilisé Flexbox pour organiser les éléments du formulaire.

* `display: flex` active le système Flexbox.
* `flex-direction: column` place les éléments verticalement.
* `align-items: center` centre les éléments horizontalement.

J'ai également utilisé :

* `flex-wrap: wrap` permet aux éléments de passer automatiquement à la ligne lorsque l'espace est insuffisant.
* `gap: 15px` définit l'espace entre les éléments.
* La pseudo-classe CSS :focus permet de mettre en évidence un champ lorsqu'il est sélectionné.

Aprés avoir sauvegarder, j’ai vérifier en rechargeant la page web et sa fonctionne.
![image](https://hackmd.io/_uploads/SyPVo_uTzx.png)
![image](https://hackmd.io/_uploads/S1NUiuOTze.png)
Pour améliorer l'accessibilité de mon formulaire, j'ai utilisé les attributs ``for`` et`` id`` et pour la navigation,je clique sur la touche tab du clavier
![image](https://hackmd.io/_uploads/S1Qr3u_pGl.png)
pour la couleur,J'en ai choisi des  différentes pour le texte et l'arrière-plan afin de faciliter la lecture.
        

## Les problémes rencontrés
Pendant la réalisation du projet,les champ étaient très rapprochés et ne s’affichés pas correctement sur la même ligne donc j’ai utilisé le flexbox avec `flex-wrap` et `gap`(pour l’affichage) et `padding` , `margin` et `gap`(pour espacer les élement) ,pour le positionnement vertical du titre et du paragraphe j’ai utilisé `flex-direction:column`.

## Limite du projet
Même si le formulaire marche,il y’a certaine limite:
* il n’a pas de systéme de traitement coté serveur
* les données ne sont pas enregistrées dans une base de données et les validations html5 ne garantit pas à elle seule la sécurité des données.

## En résumer
### html/css

| Partie            | Éléments utilisés | Rôle                                          |
| ----------------- | ----------------- | --------------------------------------------- |
| Structure HTML    | `<!DOCTYPE html>` | Déclare le document HTML5.                    |
| Langue            | `lang="fr"`       | Définit la langue française.                  |
| Encodage          | `UTF-8`           | Affiche correctement les caractères spéciaux. |
| En-tête           | `<header>`        | Contient le titre et la présentation.         |
| Contenu principal | `<main>`          | Contient le formulaire.                       |
| Formulaire        | `<form>`          | Crée le formulaire de contact.                |
| Regroupement      | `<fieldset>`      | Regroupe les champs par catégorie.            |
| Titre du groupe   | `<legend>`        | Donne un titre à chaque groupe.               |
| Intitulé          | `<label>`         | Identifie chaque champ.                       |
| Saisie            | `<input>`         | Permet de saisir des informations.            |
| Message           | `<textarea>`      | Permet d'écrire un texte long.                |
| Bouton            | `<button>`        | Permet de soumettre le formulaire.            |
| Pied de page      | `<footer>`        | Affiche les informations de fin de page.      |

### Les attributs HTML important et Les propriétés CSS utilisées

| Attribut      | Fonction                   | Exemple                   |
| ------------- | -------------------------- | ------------------------- |
| `id`          | Identifie un élément.      | `id="nom"`                |
| `for`         | Relie un label à un champ. | `for="nom"`               |
| `name`        | Nomme une donnée envoyée.  | `name="nom"`              |
| `type`        | Définit le type de saisie. | `type="email"`            |
| `required`    | Rend le champ obligatoire. | `required`                |
| `pattern`     | Définit un format précis.  | `pattern="[0-9]{10}"`     |
| `placeholder` | Affiche une indication.    | `placeholder="Votre nom"` |

| Propriété          | Fonction                                   |
| ------------------ | ------------------------------------------ |
| `color`            | Change la couleur du texte.                |
| `background-color` | Change la couleur du fond.                 |
| `font-family`      | Définit la police.                         |
| `font-size`        | Définit la taille du texte.                |
| `margin`           | Définit les marges extérieures.            |
| `padding`          | Définit les espaces intérieurs.            |
| `border`           | Ajoute une bordure.                        |
| `border-radius`    | Arrondit les coins.                        |
| `text-align`       | Aligne le texte.                           |
| `display: flex`    | Active Flexbox.                            |
| `flex-direction`   | Définit la direction des éléments.         |
| `flex-wrap`        | Autorise le retour à la ligne.             |
| `align-items`      | Aligne les éléments sur l'axe transversal. |
| `gap`              | Définit l'espace entre les éléments.       |

### Bilan du projet

| Étapes              | Objectifs                       | Résultat                 |
| ------------------- | ------------------------------- | ------------------------ |
| 1. HTML             | Construire le formulaire.       | ✅                        |
| 2. CSS              | Améliorer le design.            | ✅                        |
| 3. Flexbox          | Organiser les champs.           | ✅                        |
| 4. Accessibilité    | Faciliter la navigation.        | ✅ |
| 5. Validation HTML5 | Vérifier les saisies.           |✅                 |
| 6. Tests            | Vérifier le résultat dans Edge. | ✅                        |
| 7. Documentation    | Expliquer le travail réalisé.   | ✅                        |
