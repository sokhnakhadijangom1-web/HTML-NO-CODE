# Projet 4 — Refonte responsive d'un site existant

![Capture d'écran 2026-11-04 131439](https://hackmd.io/_uploads/BJmpIo_6Mg.png)
![Capture d'écran 2026-11-04 131539](https://hackmd.io/_uploads/HJnpLo_pfx.png)
![Capture d'écran 2026-11-04 131702](https://hackmd.io/_uploads/r18CLiOaMg.png)
![image](https://hackmd.io/_uploads/BJSaGnYaMe.png)

![Capture d'écran 2026-11-04 131713](https://hackmd.io/_uploads/BJJ1Dsu6zl.png)
![Capture d'écran 2026-11-04 131721](https://hackmd.io/_uploads/ry5JPouTMx.png)
![Capture d'écran 2026-11-04 133736](https://hackmd.io/_uploads/B1HHwsd6fe.png)
![Capture d'écran 2026-11-04 133751](https://hackmd.io/_uploads/BkRrDi_pGx.png)
![Capture d'écran 2026-11-04 133805](https://hackmd.io/_uploads/BkKLvoOTMe.png)
Voici le site utilisé pour notre ppe.
C’est le site d’un café appellé pixel café qui met en avant ses services.
##  Analyse du site pixel café

Pour voir si le site s’adapte à tout type d’écran,je vais sur les devTools en cliqu’en sur `F12` puis je clique sur l’icone tablette/téléphone et je sélection les 3 types d’écrans et  j’ai obtenu comme résultat:
* Pour la largeur d’une tablette,je remarque que le menu est encore horizontale,qu’il manque un peu d’espace ,le formulaire occupe beaucoup de place
![Capture d'écran 2026-11-05 133243](https://hackmd.io/_uploads/rJKEP-s6fe.png)

* Pour la largeur d’un site,je remarque que le site s’affiche correctement,la présentation du café est bien organiser,les cartes sont cote à cote et le contenu est lisible.
![Capture d'écran 2026-11-05 133320](https://hackmd.io/_uploads/rk_qDZspMl.png)

* Pour la largeur d’un téléphone ,les liens et le texte deviennent très petits rt restent horizontaux,les textes et le bloc restent cote à cote ainsi que les cartes et le formulaire n’occupe pas correctement l’espace disponible.
## Les Problémes identifiés
voici les problèmes que j’ai identifié dans la configuration du site:
### pour le HTML
* la balise `<head>
 <meta name="viewport" content="width=device-width, initial-scale=1.0"> ` n’est pas présent dans le code donc le site ne peut pas s’adapter au différent type d’écran d’où les problémes d’adaptations.
 ![image](https://hackmd.io/_uploads/ryfbsZj6Gl.png)
 
### pour le CSS
*  Premièrement , pour tout le fichier,l’instruction ` box-sizing: content-box;`n’est pas adéquoit pour les téléphone car au lieu d’adapter le site au type d’écran,elle augmente la largeur des élements. 
![image](https://hackmd.io/_uploads/r1rAXGjafl.png)

* Deuxièment ,pour le code sur la mise en page du body,l’instruction `min-width: 1100 px;`impose une largeur minimale  de 1100 pixels alorsque le téléphone est de 393 pixels de largeur.
![image](https://hackmd.io/_uploads/rJZPpZs6fg.png)
* Troisièment,dans le header,le main,le footer et le hero, l’instruction `width: 1100px` fixe la largeur à 1100 pixels or le téléphone fait 393 pixels de largeur.
 ![image](https://hackmd.io/_uploads/H1cENfoTfl.png)
![image](https://hackmd.io/_uploads/S17U4fs6Ml.png)
![image](https://hackmd.io/_uploads/Sk1tEMipfg.png)
![image](https://hackmd.io/_uploads/SkPgSGiTzl.png)


* Quatrièment,dans le card,l’instruction `width: 350px` fixe la largeur à 350 pixels  par carte or sur le téléphone ,trois cartes de 350 pixels ne peuvent pas tenir côte à côte.
![image](https://hackmd.io/_uploads/Hy7VBMsTzx.png)

* Cinquièment,dans le formulaire, les dimensions sont fixent donc Sur un écran de 393 pixels, les champs risquent de dépasser.
![image](https://hackmd.io/_uploads/BkBUSMiTze.png)

##  Les solutions
Commançons par le fichier HTML puis sauvegardons:
Ajoutons la balise viewport:
![image](https://hackmd.io/_uploads/ByqxDfsaMx.png)
Passons au fichier CSS:

* Au niveau du fichier,je change `box-sizing: content-box;` par `box-sizing: border-box;`
![image](https://hackmd.io/_uploads/B1nODGsaGg.png)
* Pour le body,le header,le main,le footer et le hero,je change `width: 1100px;` en `width: 100%; max-width: 1100px;`
![image](https://hackmd.io/_uploads/rk5bKfj6Ml.png)

![image](https://hackmd.io/_uploads/SJ1ZtfsaGg.png)
![image](https://hackmd.io/_uploads/H1RGFfsTfx.png)
![image](https://hackmd.io/_uploads/HJC7KzoTzx.png)
![image](https://hackmd.io/_uploads/SkwUFfo6fg.png)
* pour hero,remplaçons `height: 360px;`par `height:auto;`
![image](https://hackmd.io/_uploads/SJ_w9MiTfx.png)
![image](https://hackmd.io/_uploads/HyYV2GsTfx.png)
![image](https://hackmd.io/_uploads/By3ahGjpzl.png)
* Passons par au card,le formulaire et le footer
![image](https://hackmd.io/_uploads/Sy82AGi6Ml.png)
![image](https://hackmd.io/_uploads/SJ8ARzjpzx.png)
![image](https://hackmd.io/_uploads/HkF11mipGx.png)

Aprés avoir mieux organiser le fichier,voici ce que j‘obtient:
![image](https://hackmd.io/_uploads/r1mRZ7iaMg.png)
![image](https://hackmd.io/_uploads/HktyzQopzx.png)
![image](https://hackmd.io/_uploads/B1hZGmsafe.png)
![image](https://hackmd.io/_uploads/S1Rff7spzl.png)
![image](https://hackmd.io/_uploads/HkAmf7jTzl.png)



Maintenant testons sur Edge et FireFox:
* Sur Edge:
* ![image](https://hackmd.io/_uploads/r1gFzmopGe.png)

forma téléphone
![image](https://hackmd.io/_uploads/H1ZsGmopGe.png)
forma mini tablette
![image](https://hackmd.io/_uploads/BJBTG7oafl.png)
forma tablette
![image](https://hackmd.io/_uploads/HkcyXXopfg.png)
forma site 
C’est bon.
* sur FireFox:
![image](https://hackmd.io/_uploads/HyX5mXopMe.png)
forma téléphone
![image](https://hackmd.io/_uploads/S1m3Qmopfl.png)
forma mini tablette
![image](https://hackmd.io/_uploads/SJ4xE7jaze.png)
forma tablette
![image](https://hackmd.io/_uploads/HkxfVXiTzl.png)
forma site 
## Conclusion

En résumé:
| Partie | Éléments étudiés | Problèmes identifiés | Solutions apportées / Notions utilisées |
|---|---|---|---|
| Analyse | Site Pixel Café | Le site ne s'adapte pas correctement aux petits écrans. | Tests avec les outils développeur (`F12`). |
| HTML | Balise `<meta viewport>` | Absence de configuration pour l'affichage mobile. | Ajout de `<meta name="viewport" content="width=device-width, initial-scale=1.0">`. |
| CSS | `box-sizing: content-box` | Le padding et les bordures augmentent la largeur des éléments. | Remplacement par `box-sizing: border-box`. |
| CSS | `min-width: 1100px` | Impose une largeur minimale trop importante pour les téléphones. | Suppression de la largeur minimale. |
| Header | `width: 1100px` | L'en-tête ne s'adapte pas aux petits écrans. | Utilisation de `width: 100%` et `max-width: 1100px`. |
| Main | `width: 1100px` | Le contenu principal dépasse sur mobile. | Utilisation d'une largeur adaptable. |
| Hero | `height: 360px` | La hauteur fixe peut empêcher l'affichage de tout le contenu. | Remplacement par `height: auto`. |
| Hero | Texte et bloc image | Les éléments restent côte à côte sur téléphone. | Utilisation de Flexbox et des Media Queries. |
| Cards | `width: 350px` | Les trois cartes ne tiennent pas côte à côte sur téléphone. | Adaptation des dimensions et organisation verticale. |
| Formulaire | Dimensions fixes | Les champs risquent de dépasser de l'écran. | Utilisation de `width: 100%` et `max-width`. |
| Footer | Largeur fixe | Le pied de page ne s'adapte pas aux différentes tailles d'écran. | Utilisation de `width: 100%` et `max-width`. |
| Responsive | Media Queries | Le site doit s'adapter aux différentes résolutions. | Utilisation de `@media screen and (max-width: 768px)`. |
| Tests | Edge et Firefox | Vérifier le comportement sur plusieurs appareils. | Tests sur téléphone, mini-tablette, tablette et ordinateur. |
| Résultat | Site Pixel Café | Le site est mieux adapté aux différentes tailles d'écran. | Vérification finale sur Edge et Firefox. |


