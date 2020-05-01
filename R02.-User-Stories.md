# Différents types d'utilisateurs :  
Visiteur : Personne visitant le site sans y être inscrit.

Utilisateur : Personne étant inscrit sur le site et ayant accès a plus de fonctionnalités qu'un visiteur.

Administrateur : Personne pouvant gérer/modifier certaines choses sur le site (ajout de peinture/événement).

Client : Personne pour qui le site est créé. Le client est également administrateur.


# User Stories
## User Story n°1 : Lien vers les différentes pages 
En tant que client je souhaite séparer mon site web en plusieurs pages distinctes pour structurer celui-ci. Chacune des pages doivent être accessible a tout moment et doivent être clairement visibles.

En tant qu'utilisateur, je souhaite avoir un lien vers les différentes pages du site afin de pouvoir y naviguer aisément. Le but du site internet étant d'avoir des informations claires et précises sur l'artiste peintre, je souhaite avoir un accès direct au différents volets de l'artiste pour cibler ma recherche efficacement.
Organisation des pages : 
 - accueil : page d'accueil du site web
 - Galerie : liste de photos des œuvres de l'artiste
 - Biographie : information sur l'artiste
 - Evénement : liste des événements auxquels l'artiste participe
 - Contact : formulaire permettant d'envoyer des mails à l'artiste

Pour faciliter le déplacement a travers le site, les différents onglets se trouveront constamment en haut de page.
![barre de navigation](https://user-images.githubusercontent.com/56077969/79898396-8212d380-840b-11ea-98cb-ebf4120ce8eb.png)

Celle-ci serait fini lorsque l'utilisateur aura accès a toute les pages, juste en cliquant sur les boutons menant a celles-ci

## User Story n°2 : Affichage de la galerie photo
En tant qu'utilisateur, je souhaite avoir accès à une galerie photo afin de visualiser les différentes œuvres effectuées par l'artiste. 
![galerie](https://user-images.githubusercontent.com/56077969/80071512-0c128780-8545-11ea-8bd4-807c053a941e.PNG)
Le but du site étant d'avoir accès à différentes informations à propos de l'artiste, cette galerie montrerait l'ensemble des œuvres sous forme de damier. Cette galerie ne serait qu'une simple exposition des œuvres, mais en cliquant sur celles-ci, une explication détaillée s'afficherait (c.f. User Story n°9).

Cette user story serait finie lorsque les photos s'afficheront de manière correspondante à la demande du client sur le site en production.

## User Story n°3 : Liste des événements
En tant qu'utilisateur, je souhaite avoir accès aux différents événements proposés par l'artiste. En effet, le but premier du site étant d'avoir accès à différentes informations concernant l'artiste, le fait de savoir à quels événements celle-ci participe est un point primordial pour les utilisateurs. En effet, c'est un moyen simple et efficace pour rencontrer l'artiste dans son milieu professionnel tout en pouvant discuter avec celle-ci et observer ses œuvres autrement que par un biais numérique sur ce site internet. Cette liste d'événements, je la souhaite sous forme d'un événement par ligne, accompagné d'une photo descriptive de celui-ci afin d'avoir un aperçu rapide de ce à quoi ça ressemble. Je souhaite également avoir des informations supplémentaires sur un événement lorsque je clique sur la ligne correspondante (c.f. User Story n° 10)

Cette user story serait finie lorsque les utilisateurs auront accès a la liste des événements de la manière demandée par le client.
 
## User Story n°4 : Biographie de l'artiste
En tant qu'utilisateur, je souhaite avoir accès à une page contenant la biographie de l'artiste afin d'en savoir plus sur celui-ci. En effet, le but du site étant de découvrir les œuvres de l'artiste ainsi que l'artiste en elle-même, une page développant les points important de sa vie se doit de se trouver sur le site internet de l'artiste. Cette biographie peut même permettre de mieux comprendre certaines œuvres, tirées de l'expérience et de la vie de l'artiste.
## User Story n°5 : Modification de la galerie
En tant qu'administrateur, je veux pouvoir ajouter/supprimer des photos de ma galerie afin de la tenir à jour en fonction des dernières œuvres crées et des œuvres que je souhaite enlever.
## User Story n°6 : Modification d’événements
En tant qu'administrateur, je souhaite pouvoir ajouter des événements à mon site afin de le garder à jour.
## User Story n°7 : Modification de la biographie
En tant qu’administrateur, je souhaite pouvoir modifier le texte/les photos de ma biographie afin de la garder à jour.
## User Story n°8 : Modifications des images d'accueil
En tant qu’administrateur, je souhaite pouvoir modifier les images de ma page d'accueil afin de la garder à jour.
## User Story n°9 : Description des photos
En tant qu'utilisateur, je souhaite pouvoir cliquer sur une photo afin de pouvoir connaitre plus de détail sur l'œuvre la concernant telle que : 
* Sa description.
* Son nombre de like.
* Certains commentaires.
## User Story n°10 : Description des événements
En tant qu'utilisateur, je souhaite pouvoir cliquer sur un événement afin d'avoir plus de détail sur celui-ci, comme le lieu ou les autres participants.
## User Story n°11 : Photos défilantes 
En tant qu'utilisateur, je souhaite avoir un aperçu des œuvres de l'artiste sur la page d'accueil afin de me faire un premier avis.
## User Story n°12 : Présence du logo / nom
En tant que client, je souhaite avoir mon nom d'artiste ainsi que mon logo affiché sur chaque page afin de pouvoir faire un rappel à ma marque.
## User Story n°13 : Système de mail
En tant qu'utilisateur, je souhaite pouvoir envoyer des mails afin de rentrer en contact avec l'artiste pour diverses raisons.
## User Story n°14 : Photos biographie
En tant qu’utilisateur, je souhaite avoir quelques photos accompagnant la biographie afin de lui donner un côté plus esthétique et de me donner des exemples.
## User Story n°15 : Tri des photos
En tant qu'utilisateur, je souhaite pouvoir trier les photos des différentes œuvres afin de pouvoir mieux m'y retrouver.
## User Story n°16 : Création d'un compte utilisateur
En tant qu'utilisateur, je souhaite pouvoir créer un compte afin de pouvoir recevoir des notification ou/et pouvoir commenter / liker les différentes œuvres.
Cette fonctionnalité permet de passer du statut de "visiteur" à "utilisateur" sur le site.
Fonctionnement : 
1. En tant que visiteur j'accède a la page d'enregistrement depuis la page d’accueil.
![compte enregistrement](https://user-images.githubusercontent.com/56077969/79896312-7ffb4580-8408-11ea-8eed-4cc5e7bb05a2.png)

2. Je clique ensuite sur le bouton "inscription".
![inscription](https://user-images.githubusercontent.com/56077969/79896415-a15c3180-8408-11ea-80c1-c21bf9df0e15.png)

3. Sur cette page je complète Le formulaire permettant de m'enregistrer en respectant quelques règles : 
* Nom / Prénom : seulement minuscules et majuscules.
* E-mail : e-mail existant. 
* Mot de Passe : au moins 1 minuscules / 1 majuscule et 1 chiffre (le mot de passe est caché mais il est possible de le voir).
* Confirmation du mot de passe : remettre la même chose que le 1er mot de passe.
* Notifications : cocher au choix.

4. Une fois le formulaire complété, j'appuie sur le bouton "valider", en cas de problème je change les champs posant problème pour que cela fonctionne.
![valider](https://user-images.githubusercontent.com/56077969/79896465-b5079800-8408-11ea-90a7-b257352513de.png)
Critères de validation : 
 - Le visiteur parvient a rejoindre la page d'inscription
 - l'utilisateur parvient a se connecter avec son compte

 - Une adresse mail ne peut être utilisée une seule fois
 - Le mot de passe de l'utilisateur corresponds aux critères cités ci dessus
## User Story n°17 : Système de notifications 
En tant qu'utilisateur, je souhaite pouvoir recevoir des notifications afin de rester au courant des actualités sur le site.
## User Story n°18 : Système de commentaires / avis
En tant qu'utilisateur, je souhaite pouvoir laisser un avis sur les photos afin d'en informer l'artiste.
## User Story n°19 : Système de favori
En tant qu'utilisateur, je souhaite pouvoir enregistrer certaines œuvres en favori afin de pouvoir les retrouver plus aisément par la suite.  
## User Story n°20 : Envois de mail notificatif a l'artiste
En tant qu'administrateur, je souhaite recevoir des mails lors de messages sur le site afin de m'en tenir informer.
## User Story n°21 : Réseaux sociaux
En tant qu'utilisateur, je souhaite avoir des liens directs vers les réseaux sociaux de l'artiste, afin de rester au courant.
## User Story n°22 : Choix des langues
En tant qu'utilisateur, je souhaite pouvoir changer la langue du site afin de comprendre si je ne comprends pas le français.
