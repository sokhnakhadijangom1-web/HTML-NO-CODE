# Projet 5 — Comparatif Code vs No-Code pour un cahier des charges client

Le client veut un site qui présente  son application de cybersécurité et qui permet de le télécharger via ce dernier.
Afin de répondre à sa requête,
Je vais mettre en place le site avec les deux méthode et les comparais.
## Construction du site: Code vs No-Code
Pour developper ce site,j’y mettre:
* un titre
* un slogan 
* les avantages
* un bouton reliant le site
* une image en arrière-plan.

### HTML/CSS

je vais commencer avec le code html/css:
premièrement dans vs code,je crée un fichier html,un css et j’enregistre dans le dossier l’image de l’arriére-plan:
```
super-secureapp/
│
├── ppe5.html
├── ppe5.css
│
└── images/
    └── ChatGPT Image 3 nov. 2026, 09_53_12.png
```
![image](https://hackmd.io/_uploads/S1PEATn6Gx.png)
Après avoir mis en place les fichiers nécessaires,je vais sur le fichier html et je met en place le code :
```
<!DOCTYPE html>
<html lang="fr">

<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Super SecureApp - Cybersécurité</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <main>

        <!-- Présentation de l'application -->

        <section class="presentation">

            <h1>Super SecureApp</h1>

            <p class="slogan">
                Protéger vos données grâce à notre super application.
                <br>
                C'est votre super héros !
            </p>

            <!-- Les avantages -->

            <div class="avantages">

                <article class="carte">

                    <h2>⚡ Rapide et simple</h2>

                    <p>
                        Facile à télécharger et à configurer.
                    </p>

                </article>

                <article class="carte">

                    <h2>🛡️ Sécurité renforcée</h2>

                    <p>
                        Protéger vos données en temps réel.
                    </p>

                </article>

                <article class="carte">

                    <h2>📱 Multi-appareils</h2>

                    <p>
                        Jusqu'à 7 appareils :
                        mobile, PC, smartphone...
                    </p>

                </article>

            </div>

            <!-- Bouton -->

            <a href="#decouvrir" class="bouton">
                Essayer dès maintenant
            </a>

        </section>

        <!-- Image de cybersécurité -->

        <section class="image-cyber" id="decouvrir">

            <h2>Votre sécurité, notre priorité</h2>

        </section>

    </main>

    <footer>
        <p>© 2026 Super SecureApp - Tous droits réservés.</p>
    </footer>

</body>

</html>
```
![image](https://hackmd.io/_uploads/rJ0C06npMl.png)
![image](https://hackmd.io/_uploads/S1Re1R26ze.png)

J’ai utilisé les balises suivants:

| Balise | Explication |
|---|---|
| `<main>` | Contenu principal du site |
| `<section>` | Regroupe une partie du site |
| `<h1>` | Titre principal |
| `<h2>` | Sous-titre |
| `<p>` | Paragraphe |
| `<div>` | Conteneur permettant d'organiser les éléments |
| `<article>` | Présente un avantage de l'application |
| `<a>` | Crée un lien ou un bouton |
| `<footer>` | Pied de page |
| `class` | Permet de sélectionner un élément en CSS |
| `id` | Identifie un élément unique de la page |

Ensuite,je vais sur le fichier css et je vais créerl’interface moderne du site:

```
/* Configuration générale */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Corps de la page */

body {
    font-family: Arial, sans-serif;
    background-color: #f5f3ff;
    color: #222;
    line-height: 1.6;
}

/* Présentation */

.presentation {
    background-color: white;
    padding: 60px 30px;
    text-align: center;
}

/* Titre principal */

h1 {
    color: #7435d8;
    font-size: 42px;
    margin-bottom: 20px;
}

/* Slogan */

.slogan {
    font-size: 22px;
    margin-bottom: 40px;
}

/* Conteneur des avantages */

.avantages {
    display: flex;
    justify-content: center;
    gap: 25px;
    margin-bottom: 40px;
}

/* Cartes */

.carte {
    background-color: #f3edff;
    border: 2px solid #c59aff;
    border-radius: 15px;

    padding: 25px;
    width: 300px;

    transition: transform 0.3s;
}

/* Animation au survol */

.carte:hover {
    transform: translateY(-8px);
}

/* Titres des cartes */

.carte h2 {
    color: #6730c3;
    font-size: 21px;
    margin-bottom: 15px;
}

/* Paragraphes des cartes */

.carte p {
    font-size: 16px;
}

/* Bouton */

.bouton {
    display: inline-block;

    background-color: #3512e8;
    color: white;

    padding: 15px 30px;

    text-decoration: none;
    font-size: 18px;

    border-radius: 8px;

    transition: background-color 0.3s;
}

/* Effet au survol */

.bouton:hover {
    background-color: #7435d8;
}

/* Section image */

.image-cyber {
    min-height: 450px;

    background-image: url("images/cybersecurite.jpg");

    background-size: cover;
    background-position: center;

    display: flex;
    align-items: center;
    justify-content: center;
}

/* Texte sur l'image */

.image-cyber h2 {
    color: white;
    background-color: rgba(30, 10, 80, 0.75);

    padding: 20px;
    border-radius: 10px;

    text-align: center;
}

/* Pied de page */

footer {
    background-color: #170b38;
    color: white;

    text-align: center;
    padding: 20px;
}
```
Et pour le responsible:
```
/* Version tablette */

@media screen and (max-width: 900px) {

    .avantages {
        flex-wrap: wrap;
    }

    .carte {
        width: 45%;
    }

    h1 {
        font-size: 34px;
    }

}

/* Version téléphone */

@media screen and (max-width: 600px) {

    .presentation {
        padding: 30px 15px;
    }

    h1 {
        font-size: 28px;
    }

    .slogan {
        font-size: 17px;
    }

    .avantages {
        flex-direction: column;
        align-items: center;
    }

    .carte {
        width: 100%;
        max-width: 350px;
    }

    .bouton {
        font-size: 16px;
        padding: 12px 20px;
    }

    .image-cyber {
        min-height: 300px;
    }

}
```
![image](https://hackmd.io/_uploads/B17feA2pze.png)
![image](https://hackmd.io/_uploads/Hkq7e0nazx.png)
![image](https://hackmd.io/_uploads/HJUBlChazx.png)
![image](https://hackmd.io/_uploads/SyaPlRh6Ge.png)
![image](https://hackmd.io/_uploads/SJ97DC2aMe.png)
![image](https://hackmd.io/_uploads/rkorDA2pMg.png)

Pour le responsible ,j’ai utilisé les propriétés suivantes:
| Propriété CSS | Utilité |
|---|---|
| `@media` | Applique des styles selon la taille de l'écran |
| `max-width: 900px` | Adaptation aux tablettes |
| `max-width: 600px` | Adaptation aux téléphones |
| `flex-direction: column` | Place les cartes verticalement |
| `flex-wrap: wrap` | Permet aux cartes de passer à la ligne |
| `width: 100%` | Adapte la largeur à l'espace disponible |
| `background-size: cover` | Remplit la zone avec l'image sans la déformer |

### Pour le No-Code
pour le no-code,voir le lien suivant:https://hackmd.io/@Didija2007/HyJ2lfDpMg

## Mesure et comparaison
J’ai réalisé un chronomètre ,pour chaque méthode utilisée,dans le tableau ci-dessous:
| Mesure | HTML/CSS | Carrd |
|---|---|---|
| Temps de réalisation |21min05.05s| 10min02.03s |
| Nombre de modifications |    21 |   05 |
| Difficulté rencontrée | le responsive est très important donc sa m‘a pris du temps pour l’écrire surtout avec l’orthographe et les propriétés dont j’ai besoin | Certaines des fonctionnalités sont payantes donc certaines dispositions sont impossible à réaliser sans payé|

## Tableau comparatif
Pour répondre au besoin du client,j’ai réalisé un tableau comparatif des deux méthodes selon plusieurs critères.


| Critères | Développement Code (HTML/CSS) | Développement No-Code (Carrd) |
|---|---|---|
| Temps de réalisation | Demande du temps pour écrire le HTML, le CSS et corriger les erreurs. | Plus rapide grâce à l'interface visuelle et aux éléments prédéfinis. |
| Facilité d'utilisation | Nécessite des connaissances en HTML et CSS. | Facile à utiliser, même pour un débutant. |
| Personnalisation | Permet de modifier précisément les couleurs, les tailles, les espacements et la structure. | Personnalisation possible selon les options proposées par Carrd. |
| Flexibilité | Très flexible, on peut ajouter et modifier des éléments selon ses besoins. | Plus limitée par les fonctionnalités de la plateforme. |
| Responsive | Nécessite d'utiliser des Media Queries pour adapter le site aux différents écrans. | Permet de gérer l'affichage responsive à travers les outils de l'éditeur. |
| Maintenance | Il faut modifier directement les fichiers HTML et CSS. | Les modifications se font directement depuis l'éditeur. |
| Performance | Dépend de la qualité du code, des images et de l'optimisation. | Dépend de la plateforme, des éléments utilisés et de l'optimisation. |
| Coût | HTML et CSS sont gratuits. L'hébergement peut être payant. | Carrd propose une offre gratuite et des offres payantes selon les fonctionnalités. |
| Sécurité | Le développeur doit prendre en compte la sécurité du code et de l'hébergement. | Une partie de la sécurité technique est prise en charge par la plateforme. |

### Résultat de la comparaison

Le développement avec HTML/CSS offre davantage de liberté et de contrôle sur la création du site. En revanche, Carrd permet de réaliser rapidement une page web sans avoir besoin de maîtriser le code.
elles permettent tous les deux de coder mais,elles répondent à des besoins diffèrents.
## Recommandation 
Aprés avoir codé avec la méthode traditionnel(HTML/CSS) et le No-code(Ex:carrd),je crecommande au client de choisir la méthode traditionnelle(html/css).
En effect,le HTML/css offre des avantages très intéresant pour le client:
* *plus de libéreté*:le html/css  permet au client de placer,customiser comme il veut le site
* *la flexibilité et l’évolution*:on peut ajoutet comme on veux des nouvelle fonctionnalité sans qu’il ne supprime ou détruit le code originale
* *meilleur controle et indépendance*: elle permet de maitriser le code,du design et de la personnalisation des éléments,mais aussi moins de dépendances des fonctionnalités et contraintes de la plateforme No-code.
Cependant,le devellopement traditionnel demande davantage de connaissances techniques et un entretien du code mais il faut aussi prendre en compte l’hébergement et la sécurité du site.
En conclusion,certe le carrd est une solution rapide et facile à utiliser mais le html/css vous offre une liberté créative,une indépendance dans la gestion du site mais aussi ,elle permet au client de faire évoluer son site dans le temps.