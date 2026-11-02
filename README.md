# Projet 1 — Site vitrine pour un artisan local
J’ai choisie de faire un site vitrine pour un peintre indépendant.
Pour le faire,j’ai structuré le contenu en section afin d’y respecter les conditions demandèes qui sont:
.Accueil,
.Services proposés,
.Conctact.

D’abord,j’ai mis en place un document html sur VS ainsi qu‘un pour le css.
j’ai mis en place le squelette du fichier html avec les balice du type DOCTYPE html, html et body puis j’ai commencé à diviser en section avec la balise section, dans le body ,les éléments demandés par le clients.Après avoir bien structurer mon fichier ,je les remplis des informations fournies par le cliens ainsi que des images de certaines de ces illustrations en veillant à ce que les images fournies soit dans le même document afin de pouvoir les lier.
![Capture d'écran 2026-11-02 094244](https://hackmd.io/_uploads/S1Kj4RSaMe.png)
![Capture d'écran 2026-11-02 093741](https://hackmd.io/_uploads/SJPrH0Hpfl.png)
Aprés avoir sauvegarder le fichier,je passe au fichier au css.
J’ai mis en place les codes me permettant de mettre en forme le site.
![Capture d'écran 2026-11-02 102955](https://hackmd.io/_uploads/H1xKFAS6fl.png)
![image](https://hackmd.io/_uploads/HyrviCr6Gg.png)
Aprés avoir sauvegarder et lier les deux fichiers,je vérifie sur Edge et FireFox si le site vitrine fonctione ainsi que le responsible simple. Je vais sur explorateur puis je clique sur le fichier et je l’ouvre.
![image](https://hackmd.io/_uploads/Sk_KnCr6fx.png)
![image](https://hackmd.io/_uploads/SJlao30rpzx.png)
![image](https://hackmd.io/_uploads/B1c3hCH6fe.png)
![image](https://hackmd.io/_uploads/ryDi4yIpMe.png)

Le site fonctionne parfaitement sur edge .Je vais ensuite sur FireFox pour voir.
![image](https://hackmd.io/_uploads/H1B0R0BaMl.png)
Sur FireFox,les images ne s‘afiicher pas donc,j’ai cherché le probléme puis je me suis rendue compte que le chemin utilisè pose problème selon le navigateur qui est ici FireFox.Alors,j‘ai modifié le chemin en vérifiant d’abord que les images sont de le même dossier que les fichiers html et css et,sa à fonctionner.
![image](https://hackmd.io/_uploads/B1o--y8aGg.png)

![image](https://hackmd.io/_uploads/HyJXZJIpGg.png)

![image](https://hackmd.io/_uploads/BJP4b186fl.png)
![image](https://hackmd.io/_uploads/SJoA4kU6Ge.png)

Maitenant que j’ai fini,je vérifie si je n’ai pas commis d’erreur dans le code et j’ai remarquer que j’ai donner au deux h2 des identifiants dèja prèsent dans leur sections donc je les ai enlevè.
![image](https://hackmd.io/_uploads/rkd0GyIpfx.png)
je fais la même chose pour le css et j’ai rectifier le . que j’ai mis devant section,la marge que j’ai mis à 1 au lieu de 0 et le a que j’ai mis devant le nav.
![image](https://hackmd.io/_uploads/HyZsXkLpzl.png) et j’ai obtenu comme résultat:
![image](https://hackmd.io/_uploads/S1llNJUaMg.png)
![image](https://hackmd.io/_uploads/rk2e41U6zx.png)
sur Edge et :
![image](https://hackmd.io/_uploads/SyUmN1Ipfx.png)
![image](https://hackmd.io/_uploads/B1IVVJIpzg.png)
sur FireFox.
En résumé:

| Étapes            | Travail réalisé                                                                     | Notions et outils utilisés                                          |
| ----------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| 1. Préparation    | Choix du projet : création d'un site vitrine pour un peintre indépendant.           | Organisation du projet                                              |
| 2. Structure HTML | Création de la structure de la page avec un en-tête, un menu et plusieurs sections. | `html`, `head`, `body`, `header`, `main`, `section`                 |
| 3. Présentation   | Ajout du texte de présentation de l'entreprise.                                     | `h1`, `h2`, `p`                                                     |
| 4. Services       | Présentation des prestations proposées par le peintre.                              | `ul`, `li`                                                          |
| 5. Images         | Ajout de photographies pour illustrer les services.                                 | `img`, `src`, `alt`                                                 |
| 6. Navigation     | Création de liens pour accéder aux différentes parties du site.                     | `nav`, `a`, `href`, `id`                                            |
| 7. Contact        | Ajout de l'adresse email et du numéro de téléphone.                                 | `mailto`, `a`, `p`                                                  |
| 8. Mise en forme  | Création du fichier CSS pour personnaliser le site.                                 | Couleurs, polices, marges, espacements                              |
| 9. Organisation   | Organisation des éléments avec Flexbox.                                             | `display: flex`, `flex-direction`, `justify-content`, `align-items` |
| 10. Responsive    | Adaptation du site aux téléphones et aux petits écrans.                             | `@media`, `max-width`, `height: auto`                               |
| 11. Tests         | Vérification de l'affichage sur Edge et Firefox.                                    | Tests sur navigateurs                                               |
| 12. Débogage      | Recherche et correction des erreurs HTML et CSS.                                    | Sélecteurs CSS, chemins d'accès aux images                          |
