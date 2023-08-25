Auteur: Cédric De Dryver | 2TL2
## Identification des demandes fonctionnelles énoncés dans le cahier des charges:
- Mise en place de 3 sites internet:
    - Un site vitrine en type “statique” afin de présenter les différents produits que propose WoodyToys. Il n’y a pas besoin ici d’un site de type “dynamique” car WoodyToys est plutôt orienté B2B et non pas B2C.

    - Un site de vente en ligne de type “dynamique” pour permettre un flux de vente en ligne réservée aux revendeurs / partenaires commerciaux de WoodyToys (B2B).

    - Un intranet de type “ERP” permettant une meilleure gestion interne ainsi qu‘un espace de travail pour les employées de WoodyToys. Un ERP est un service de plus en plus utilisé dans les entreprises, il permet de centraliser:
        - Les contacts,
        - Les bons de ventes générés,
        - Les bons d’achats effectués,
        - Les stocks / produits,
        - La gestion du personnel,
        - Le CRM & des leads,
        - La gestion de la comptabilité
        - Et plus encore…
            
            Un ERP permet de mieux visualiser plusieurs données (parfois imbriquées entre elles) sans avoir besoin de compétences techniques et moins fastidieux que de naviguer entre plusieurs feuilles d’un tableur (comme par exemple Excel). Il permet également de voir les évolutions des données au fil du temps[1].
            
- Mise en place d’une base de données:
    - Cette base de données sera utilisée pour le site de vente en ligne ainsi que pour l’intranet. Elle servira de base de données communes à ces 2 services.

## Identification des besoins techniques des demandes fonctionnelles énoncées ci-dessus:**

- Site internet vitrine de type “statique”:

    - **Conception**: Page statique en HTML qui présente une liste de produits WoodyToys. Les produits seront définis & figés dans le code HTML.

    - **Affichage**: L’affichage, principalement géré par le CSS, devra être simple, agréable et attirant pour l’utilisateur. L’utilisation de la librairie gratuite Bootstrap est recommandée pour cette tâche.

    - **Expérience Utilisateur**: L’utilisateur devra pouvoir s’y retrouver facilement, donc pas une multitude de pages inutiles. Un accueil, une liste de produits & un About Us sera suffisant. La navigation dans le site doit se faire simplement et être très rapide. Pensez également aux personnes à handicap.

    - **Sécurité**: Un certificat SSL est fortement recommandé pour ce site. Un simple site HTTPS est un facteur de sécurité du point de vue des clients. Si ce facteur n’est pas présent, cela pourrait engendrer une perte de lead / vente, car le client n’aurait pas confiance [2]. Il faut également que le site soit accessible au grand public, et donc de le mettre dans une zone prévue à cet effet, comme par exemple une zone DMZ qui permettra au grand public d’accéder au site, tout en renforçant la sécurité en plaçant un pare-feu entre la zone DMZ et la zone interne. [3].

- Site internet vente en ligne de type “dynamique”:

    - **Conception:** Site dynamique qui requiert du développement dans le langage suivant: PHP (déterminé dans le cahier des charges). Ce site servira à afficher et vendre des produits de WoodyToys en ligne, cela nécessite donc un compte client et donc une gestion d’utilisateur. Les pages dynamiques communiqueront avec une base de données MySql (déterminé également dans le cahier des charges).

    - **Affichage**: Il va falloir mettre en place une gestion de compte, afin que les clients et autres utilisateurs puisseny consulter & gérer leurs données personnelles. Les clients devront pouvoir voir une description du produit ainsi qu’une ou plusieurs photos du produit. L’utilisation de la librairie gratuite Bootstrap est également recommandée pour cette tâche.

    - **Expérience Utilisateur:** L’Utilisateur devra donc avoir accès aux données de son compte. Les produits devront être affichés sous forme de liste avec des fonctionnalité de recherche par nom et de tri. Il doit être possible de consulter toutes les informations d’un produit si l’on souhaite (via un bouton sur la liste des produits par exemple), ainsi que de sélectionner les produits que l’utilisateur souhaite acheter. Il devra y avoir un onglet “panier” pour retrouver les articles sélectionnés, afin de pouvoir confirmer la commande et procéder au paiement.

    - **Base de données:** Ce site internet devra recevoir les informations de la base de données internet en MySql. Elle devra pouvoir rechercher les informations des comptes clients, les produits qui seront affichés et possible d’acheter. Le site générera également des données telles que les paniers des clients, et les bons de commande. La gestion des comptes clients et la gestion des commandes se fera via l’ERP.

    - **Sécurité:** Comme il y a une gestion d’utilisateurs et un système de vente, la sécurité doit être accrue. Comme pour le site vitrine, nous allons avoir besoin d’un certificat SSL. Le site se trouvera également dans la zone DMZ mais fera appel à la base de données qui se trouvera dans une zone plus sécurisée, comme une “Trusted Zone”. [4]


## Identification des choix architecturaux à poser [5] : 

À quoi faut-il penser ?

- ** Positionnement des services** : Les différents services, tels que le serveur web, la base de données et tout service qui pourraient nous être utile, devraient-ils être sur la même instance, et / ou sur le même serveur ? C'est un choix que l'on peut questionner. L'avantage principal de séparer les deux est d'éviter tout risque de faille de sécurité, et ainsi la renforcer. Cela dépendra donc des exigences en termes de sécurité et du budget. Demander plus d'instance ou de serveur coûte plus cher à louer et maintenir. On peut également parler de charge de trafic qui pourrait influencer ce choix, si les estimations de charge de trafic sur les sites sont importantes, il est préférable de séparer les services sur plusieurs instances et ou serveurs différents.

- ** Communication inter-services**: La communication entre les services peut se faire en local mais également sur plusieurs serveurs différents. Cependant il est plus simple de faire une connexion locale qu'une connexion distante entre plusieurs services, la sécurité et les performances seront également plus intéressantes en local. 

- ** Proxy **: Un proxy est un composant logiciel informatique, qui va être utilisé pour faciliter, surveiller les échanges entre deux hôtes. L'utilisation ici d'un proxy serait utile notamment pour filtrer le trafic malveillant, mettre en cache les requêtes et donc obtenir de meilleures performances. On peut également évoquer la mise en place d'un reverse proxy, qui va faire l'inverse d'un proxy. Il est très pratique dans le cas où plusieurs services web seraient sur un même serveur, car il va gérer lui-même la requête et rediriger vers le bon serveur, en pointant une même adresse IP, tout dépendra du nom de domaine. C'est un avantage niveau sécurité car cela permet de protéger les ressources internes.

### Justifications des choix architecturaux.

Mettre tout sur un serveur, et mettre nos services sur plusieurs instances différentes est un choix conséquent dans l'architecture d'un serveur web.

Il existe donc 2 options:

1. Tout mettre sur un même serveur : Cette option est plus accessible en matière d'infrastructure, de budget, et de sécurité. Cela dépend de la taille de l'infrastructure, des besoins et attentes en matière de charge des services. Tout sera donc installé sur un même serveur physique ou cloud. Elle est plus légère en matière de budget car cela nécessite qu'un seul serveur (à louer ou acheter), et s'en suit le coût de maintenabilité d'un seul serveur par rapport à plusieurs serveurs. Néanmoins, si une charge de trafic importante est attendue sur les services, alors cette option est à éviter car cela pourrait créer des troubles de performances dans le cas de pics de trafic ou de nombre de requêtes trop importante. Le serveur pourrait faire ce que redoute beaucoup de clients: ne plus savoir répondre intégralement, car les ressources de la machine seraient donc partagée.

2. Répartir les services sur plusieurs serveurs : Une option qui est plus couteuse, mais plus certaine en matière de charge de trafic, de performance et de sécurité. Cela rajoute une couche pour les individus malveillants qui n'auront pas accès à l'intégralité des ressources s'ils arrivent à pénétrer dans un serveur. Les capacités des services seraient décuplées et ils possèderont une ressource hardware personnelle, et donc il pourrait mieux gérer le trafic même en cas de pic inhabituel. Cependant cela demande plus de travail, que ce soit de l'installation, de maintenance ou de prix d'infrastructure.

Solutions : Woodytoys est une petite entreprise qui ne s'attend pas à une charge énorme. Elle sert principalement des clients qui font du b2b et non du b2c qui serait plus problématique dans ce cas. En tant que modèle b2b, on ne s'attend pas à avoir un pic énorme d'utilisateurs connectés en même temps. Cependant, par rapport à la sécurité, il est possible de délimiter les services sur un même serveur, grâce à la conteneurisation des services. Nous pourrions donc faire plusieurs conteneurs pour ainsi séparer nos services afin que des personnes malveillantes n'aient pas accès à toutes les ressources.

### Communication entre les serveurs web, base de données et proxy:

Le choix de la communication entre les services et le proxy est un point important dans l'architecture d'un serveur web.

- La communication entre les services [6]: Il est important que les services puissent communiquer entre eux, sinon aucunes données ne seraient accessibles depuis la base de données, et le serveur web a besoin d'avoir une instance PHP pour pouvoir afficher les pages correctement. Comme la solution choisie plus tôt est docker, une fonctionnalité importante pourrait nous être utile dans ce cas: Les réseaux docker. Docker nous permet de communiquer entre les différents services via un réseau qu'on peut paramétrer, et ainsi faire des ponts entre nos différents services pour qu'ils puissent partager certaines ressources.

- Le reverse proxy: Le reverse proxy pour notre solution est un choix adapté, car il permet plusieurs choses:

     - La gestion de charge. Le reverse proxy permet de distribuer la charge de trafic vers différents serveurs et éviter la surcharge sur l'un d'entre eux, dans la limite des capacités de notre serveur. Il peut également s'assurer de l'état des serveurs web et agir en conséquence.

     - Sécurité: Il permet de filtrer les requêtes et ainsi éviter des attaques malveillantes sur nos services.  Il permet également de mettre un voile sur l'infrastructure de notre service et ainsi cacher certains aspects aux hosts extérieurs.

     - Routage: Le reverse proxy peut être utilisé pour rediriger le trafic vers le bon service, en fonction de l'URL demandé, grâce à un service DNS qui redirige le trafic de plusieurs URL sur un seul et même serveur physique ou cloud.

## **Choix des solutions logicielles:**

Plusieurs solutions sont possibles pour mettre en place un serveur web, certains sont plus compliqués à mettre en place, d'autres ont des avantages significatifs, et d'autres on la particularité des communautés très présentes derrière afin d'ouvrir cet aspect de l'administration réseaux au grand public. Nous allons nous focaliser ici sur les logiciels de serveur web gratuit, car les options professionnelles payante sous licence (IIS notamment) sont plutôt réservées à des besoins très spécifiques et hors budget pour l'utilisation prévue dans le cas de Woodytoys.

Nous allons donc comparer 3 logiciels gratuits qui ont une très grosse part de marché dans le monde du web.

1. **Nginx**. 
>    Nginx fait partie des incontournables serveurs web, il est très utilisé dans le monde entier. C'est un logiciel libre développé par NGINX Inc et Igor Sysoev sous licence BSD-2-clauses. Sa première version est sortie en 2004 et le logiciel n'a jamais cessé d'évoluer. D'origine Russe, il oscille entre la 1ère et 2ème places de serveur web le plus utilisé au monde, selon Netcraft et W3techs. Il est également très utilisé comme reverse proxy. Il est assez modulaire et offre une certaine optimisation dans son mécanisme, il s'appuie sur des structures de données minimales, mais optimal, surtout en ce qui concerne l'allocation a la mémoire. Il est utilisé pour desservir des requêtes de page statique, ainsi que des pages dynamiques grâce à une interface FastCGI vers des serveurs applicatifs avec une technologie de répartition de charge.

2. **Apache**.
> Voici le deuxième grand nom des serveurs web, il est très utilisé dans le monde entier à se demander qui a le plus de poids dans ce secteur. Avant l'apparition de Nginx, il régnait en maitre sur Internet, étant le plus gros logiciel de serveur web du monde. Il a été créé en 1995 et maintenu au sein de la fondation Apache. Il possède un large éventail de fonctionnalité, et est également très modulaire. Il est très apprécié pour son filtrage de contenu, la réécriture d'URL et la compression de données. Grâce a certains modules, il permet de se différencier de ses concurrents, notamment grâce à Httpd Server qui est considéré comme un véritable Proxy. Les possibilités de configuration d'Apache est un de ses principaux atouts, grâce à sa hiérarchie de fichiers de configuration. Cela permet de gérer les configurations indépendamment, qui est utile pour les hébergeurs qui peuvent ainsi servir plusieurs services de clients différents grâce à un seul serveur HTTP.

3. **Lighttpd**
> Lighttpd est un logiciel de serveur web, moins connu, mais qui est reconnu comme sécurisé, rapide et flexible. Il a débuté avec sa première version parue en 2009. Il fait partie de la liste des logiciels libres,  écrits en C et distribués selon les termes de la licence BSD. Il est compatible avec plusieurs langages de programmation, comme PHP, Perl, Ruby ainsi que Python, qui sont supportés grâce à FastCGI. Son gros désavantage, principalement par rapport à Apache, c'est de ne pas supporter les fichiers .htaccess. Il est moins populaire et par conséquent, sa communauté est plus réduite, ce qui le désavantage de ses concurrents.

### Tableau de comparatif entre les 3 logiciels.
|Critère| Nginx | Apache  | Lighttpd |
|-------|-------|--------|-|
| **Complexité** | Moyennement complexe| Assez complexe | Simple |
|**Sécurité**| Très fiable | Mauvaise réputation dans le passé, mais reste très fiable| Connu pour sa sécurité |
| **Communauté** | Très active, moins importante que Apache | Très active (Apache Software Foundation | Faible communauté |
| **Modularité** | Très modulaire, reconnu pour cela | Très modulaire ( service httpd )| Très modulaire |
| **Compatibilité OS** | Orienté Linux, moins windows et MacOS | Très compatible avec une large gamme de systeme | Assez compatible (Linux, Windows, MacOS)|
| **Documentation**  | Complète | Complète | Assez complète |

### Solution choisit:

Pour une majeure partie des fonctionnalités décrites dans cette analyse, Nginx devance pas mal ses concurrents. Il est peu complexe, permet des fonctionnalités natives comme le reverse proxy. Cet outil est assez documenté et il existe également beaucoup de ressources disponibles sur le web afin de configurer selon nos besoins le logiciel Nginx.

De plus, Nginx est compatible avec les services de certification HTTPS et notamment Lets Encrypt. De plus, la rapidité et stabilité que propose ce logiciel est un plus pour l'entreprise Woodytoys. Nous pouvons également ajouter que la sécurité que dispose Nginx est un bon de garantie de la fiabilité que sera le service web de l'entreprise.

En résumé, si l'entreprise est petite et a besoin d'une solution facile à gérer, performant et sécurisée, Nginx est un excellent choix.

**Cependant**: Les deux autres solutions auraient pu également être envisageables pour Woodytoys, cependant d'autre piste d'architecture aurait été à réévaluer et nous aurions dû nous orienter vers d'autres choix applicatifs.

## Synthèse de la solution finale et de son architecture : 
### Description de l'ensemble et identification des éléments importants de la configuration : 
 - Chercher une image stable et viable de Nginx sur le site de docker.
 - Installation et prise en main.
 - Configuration des différents services web via fichier de configuration Nginx.
 - Configuration du reverse proxy.
 - Définition des noms de serveurs dans Nginx.
 - Création des entrées DNS selon les noms de serveurs.
 - Ajout des fichiers web dans le répertoire var/www/.
 - Testing du fonctionnement des sites web en HTTP.
 - Configuration HTTPS
 - Créations des certificats HTTPS
 - Testing du fonctionnement des sites web en HTTPS.

***
### Vidéo : [https://youtu.be/h8h-wbb7teQ](https://youtu.be/h8h-wbb7teQ)

> Regroupe également la sécurité Web
***

### Références: 
- [1] Odoo:
    - _Le logiciel ERP: un meilleur contrôle de tous vos processus d'entreprise_ (s. d) [https://www.afas.be/fr/blog/un-systeme-erp](https://www.afas.be/fr/blog/un-systeme-erp?gclid=Cj0KCQjw2qKmBhCfARIsAFy8buLYKsH4F6if9rsWeEInf-TChPsoR-pnhVdx56Xd0KCo6o4UBHOiSo4aAu8WEALw_wcB)
    - _Odoo About Us_ (s. d) [https://www.odoo.com/fr_FR/page/about-us](https://www.odoo.com/fr_FR/page/about-us)
- [2] SSL: 
     - _Qu'est-ce que le SSL ? | Définition du SSL_ (s. d.) [https://www.cloudflare.com/fr-fr/learning/ssl/what-is-ssl/](https://www.cloudflare.com/fr-fr/learning/ssl/what-is-ssl/)
     - _Tout savoir sur les certificats SSL ou TLS_ (s. d.) [https://www.certeurope.fr/blog/tout-savoir-sur-les-certificats-ssl/](https://www.certeurope.fr/blog/tout-savoir-sur-les-certificats-ssl/)
- [3] DMZ:
     - _Qu'est-ce qu'une zone démilitarisée (DMZ) ?_ (s. d.) [https://fr.barracuda.com/support/glossary/dmz-network](https://fr.barracuda.com/support/glossary/dmz-network)
- [4] Trusted Zone:
     - _Trusted Zone_ (s. d.) [https://sc1.checkpoint.com/documents/R80.40/SmartEndpoint_OLH/EN/Topics-EPSG/AccessZonesPolicy-trusted-zone.html](https://sc1.checkpoint.com/documents/R80.40/SmartEndpoint_OLH/EN/Topics-EPSG/AccessZonesPolicy-trusted-zone.html)
- [5] Architecture web:
     - Kumar Harsh (13 octobre 2022), _Qu’est-ce que l’architecture d’applications web ? Décomposer une application web_ [https://kinsta.com/fr/blog/architecture-application-web/](https://kinsta.com/fr/blog/architecture-application-web/)
     - (15 février 2021) _Architecture d'application Web : bonnes pratiques et guides_ [https://blog.osmova.com/architecture-application-web/](https://blog.osmova.com/architecture-application-web/)
- [6] Network Docker:
     - _Networking overview_ (s. d.) [https://docs.docker.com/network/](https://docs.docker.com/network/)
- [7] Reverse Proxy:
    - _Qu'est-ce qu'un proxy inverse ? | Explication des serveurs proxy_ (s. d.) [https://www.cloudflare.com/fr-fr/learning/cdn/glossary/reverse-proxy/](https://www.cloudflare.com/fr-fr/learning/cdn/glossary/reverse-proxy/)

- [8] Nginx:
    - _nginx for Windows_ (s. d.) [http://nginx.org/en/docs/windows.html](http://nginx.org/en/docs/windows.html)
    - _Nginx vs Apache_ (4 Octobre 2018) [https://www.keycdn.com/support/nginx-vs-apache](https://www.keycdn.com/support/nginx-vs-apache)
    - Wikipédia (4 juillet 2023) _Apache HTP Server_ [https://fr.wikipedia.org/wiki/NGINX](https://fr.wikipedia.org/wiki/NGINX)
- [9] Apache:
    - _1.12. Travailler avec les modules Apache_ (s. d.) [https://access.redhat.com/documentation](https://access.redhat.com/documentation/fr-fr/red_hat_enterprise_linux/9/html/deploying_web_servers_and_reverse_proxies/setting-apache-http-server_setting-apache-http-server)
    - Wikipédia (11 mai 2023), _Apache Software Foundation_ [https://fr.wikipedia.org/wiki/Apache_Software_Foundation](https://fr.wikipedia.org/wiki/Apache_Software_Foundation)
    - Wikipédia (9 février 2023) _Apache HTP Server_ [https://fr.wikipedia.org/wiki/Apache_HTTP_Server](https://fr.wikipedia.org/wiki/Apache_HTTP_Server)

- [10] Lighttp:
    - _Lighttpd_ (s. d.) [https://progsoft.net/fr/software/lighttpd](https://progsoft.net/fr/software/lighttpd)
    - Wikipédia (16 février 2020), _Lighttpd_ [https://fr.wikipedia.org/wiki/Lighttpd](https://fr.wikipedia.org/wiki/Lighttpd)

