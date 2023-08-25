***
### Vidéo : [https://youtu.be/h8h-wbb7teQ](https://youtu.be/h8h-wbb7teQ)
> Regroupe également les instructions de config

***

## Identification des biens

> Nous avons un serveur web Nginx, un reverse proxy lié qui redirige les requetes vers les bons services / fichiers, une base de données.
Dans nos services web, nous avons des connections avec la DB, il faut faire attention que les utilisateurs ne puissent pas rentrer tout et n'importe quoi.
Nous possèdons également un nom de domain et un serveur virtuel privé.

## Identification des risques

- Serveur Web:
    - DDoS
- Base de Donnée
    - SQL Injections
- Site Web
    - Compte Utilisateurs
        - Mot de passe en clair
        - Rainbow tables

## Choses mises en place:
- Serveur Web:
    - Certificat SSL
- Site Web:
    - Input anti injection sql

 
 