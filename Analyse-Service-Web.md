Auteur: Cédric De Dryver | 2TL2
## Identification des demandes fonctionnelles énoncés dans le cahier des charges:
- Mise en place de 3 sites internet:
    - Un site vitrine en type “statique” afin de présenter les différents produit que propose WoodyToys. Il n’y a pas besoin ici d’un site de type “dynamique” car WoodyToys est plutôt orienté B2B et non pas B2C.

    - Un site de vente en ligne de type “dynamique” pour permettre un flux de vente en ligne réservé aux revendeurs / partenaires commerciaux de WoodyToys (B2B).

    - Un intranet de type “ERP” pour permettre un meilleure gestion interne ainsi qu‘un espace de travail pour les employées de WoodyToys. Un ERP est un service de plus en plus utilisé dans les entreprise, elle permet de centraliser:
        - Les contacts,
        - Les bons de ventes générés,
***

        - Les bons d’achats effectués,
        - les stocks / produits,
        - La gestion du personnel,
        - Le CRM & des leads,
        - La gestion de la comptabilité
        - Et plus encore…
            
            Un ERP permet de mieux visualiser plusieurs données (parfois imbriquées entres elles) sans avoir besoin de compétences technique & que ce soit lus simple que de naviguer entre plusieurs feuilles d’un tableur (comme par exemple Excel). Elle permet également de voir les évolutions des données au fil du temps[^1].
            
- Mise en place d’une base de donnée:
    - Cette base de données sera utilisé pour le site de vente en ligne ainsi que pour l’intranet. Elle servira de base de donnée commune a ces 2 services.

## Identification des besoins technique des demandes fonctionnelles énoncé ci-dessus:**

- Site internet vitrine de type “statique”:
    - **Conception**: Page statique en HTML qui présente une liste de produits WoodyToys. Les produits seront défini & figé dans le code HTML.

    - **Affichage**: L’affichage, principalement géré par le CSS, devra être simple, agréable et attirant pour l’utilisateur. L’utilisation de la librairie gratuite Bootstrap est recommandé pour cette tâche.

    - **Expérience** Utilisateur: L’utilisateur devra pouvoir s’y retrouver facilement, donc pas une multitude de page inutile. Un accueil, une liste de produit & un About Us sera suffisant. La navigation dans le site doit se faire simplement & qu’elle soit très rapide. Pensez également aux personnes a handicap.

    - **Sécurité**: Un certificat SSL est fortement recommandé pour ce site. Un simple site HTTPS est un facteur de sécurité du point de vue des client, si ce facteur n’est pas présent, cela pourrait engendrer une perte de lead / vente, car le client n’aurait pas confiance (Ref 2.). Il faut également que le site soit accessible au grand public, et donc de le mettre dans une zone prévu a cet effet, comme par exemple une zone DMZ qui permettra au grand public d’accéder au site, tout en renforçant la sécurité en plaçant un pare-feu entre la zone DMZ et la zone interne. (Ref 3).

- Site internet vente en ligne de type “dynamique”:
    - **Conception:** Site dynamique qui requiert du développement dans le langage suivant: PHP (déterminé dans le cahier des charges). Ce site servira a afficher et vendre des produit de WoodyToys en ligne, cela nécessite donc un compte client et donc une gestion d’utilisateur. Les pages dynamiques communiqueront avec une base de donnée MySql (déterminé également dans le cahier des charges).

    - **Affichage**: Il va falloir mettre en place une gestion de compte, afin que les client et autre utilisateurs puisse consulter & gérer leurs données personnelles. Les clients devront pouvoir voir une description du produit ainsi qu’une ou plusieurs photo du produit. L’utilisation de la librairie gratuite Bootstrap est également recommandé pour cette tâche.

    - **Expérience Utilisateur:** L’Utilisateur devra donc avoir accès aux données de son compte. Les produits devront être affiché sous forme de liste, trié et avoir une fonctionnalité de recherche par nom, et il doit être possible de consulter toutes les informations d’un produit si l’on souhaite (via un boutons sur la liste des produits par exemple), ainsi qu’un système pour selectionner les produits que l’utilisateur souhaite acheter. Il devra y avoir un onglet “panier” pour retrouver les articles sélectionnés, afin de pouvoir confirmer la commande et procéder au payement.

    - **Base de donnée:** Ce site internet devra recevoir les informations de la base de données internet en MySql. Elle devra pouvoir rechercher les informations des comptes clients, les produits qui seront affiché et possible d’acheter. Le site générera également des données telles que les paniers des clients, et les bons de commandes. La gestion des comptes clients et la gestion des commandes se fera via l’ERP.

    - **Sécurité:** Comme il y a une gestion d’utilisateurs & un système de vente, la sécurité doit être accrue. Comme pour le site vitrine, nous allons avoir besoin d’un certificat SSL. Le site se trouvera également dans la zone DMZ mais fera appel a la base de donnée qui se trouvera dans une zone plus sécurisé, comme une “Trusted Zone”. (Ref 4.)

## Identification des choix architecturaux à poser :**
## Choix des solutions logicielles:**


***
### Références: 

[^1]: My reference.
