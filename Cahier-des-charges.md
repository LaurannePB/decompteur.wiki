# Projet

Le "décompteur" est un site léger et humoristique permettant de compter le temps qu'il reste avant la fin de la journée.\
Il affiche des images et possède un formulaire pour que chacun puisse proposer de nouvelles images.

Ce projet va me permettre d'appliquer mes cours de Symfony, et d'aller plus loin dans l'étude de ce framework.

Il me permettra aussi de m'amuser, et pourra servir de démo pour d'éventuels futurs clients/employeurs.

# Cahier des charges fonctionnel

## Caractéristiques générales
- Le site sera multilingue anglais/français. Un sélecteur de langue sera présent sur toutes les pages
- Le site respectera la RGPD et les droits d'auteur

## Page d'accueil
### Formulaire
La première fois qu'on arrive sur le site, on a un formulaire demandant : 
- L'heure de fin de la journée
- La catégorie (I need... Motivation/Help)

Ces informations sont enregistrées en cookies.

### Page principale
Une fois le formulaire validé (ou les informations présentes dans les cookies), on arrive sur la page principale.\
On voit le temps restant avant la fin de la journée, précédée d'un petit texte qui pourra être aléatoire (du genre "Hang on!", "Almost there"...)\
En dessous, on a une image correspondant à la catégorie choisie. Pour la catégorie "motivation", on voit des images avec des phrases motivantes. Pour la catégorie "Help", on voit des images humoristiques et positives.

La page sera automatiquement rechargée toutes les 3 minutes.

Un lien permet de revenir au formulaire.

## Formulaire de dépôt d'image
Un formulaire permettra à n'importe quel internaute de proposer une image dans la catégorie de son choix.\

Dans le formulaire, il faudra préciser : 
- Le fichier de l'image (seuls certains formats seront acceptés)
- Le nom de l'auteur
- Le lien vers la source de l'image (ou vers l'auteur)

Ce formulaire sera protégé par un captcha.\
Les images seront modérées à priori.

## Mentions légales
On aura une page avec les mentions légales, une page avec la politique de confidentialité et une page pour présenter le projet. Les liens vers ces pages seront présents dans toutes les pages.

## Interface d'administration
### Login
Une page à l'url cachée et complexe permettra d'accéder à l'interface d'administration. Elle sera sécurisée par un login/mot de passe. Si l'adresse IP utilisée est inconnue, elle ajoutera une validation par e-mail. Dans un premier temps, il n'y aura qu'un seul compte possible.

### Modération des images
Une fois connecté, on aura la liste de toutes les images sous forme de tableau, avec un lien pour ouvrir chaque image en lightbox.\
On pourra filtrer la liste par catégorie et état (en attente de modération/validé). Elle sera triée par date d'ajout antéchronologique.

On pourra ajouter, modifier et supprimer des images. Un bouton permettra de les accepter si elles sont en attente de modération.

# Cahier des charges technique

## Éléments
### Catégory
Une catégorie sera une enum. Il y aura 2 catégories : 
- Motivation
- Help

### Status
Un état sera une enum. Il y aura 2 états : 
- En attente de modération
- Validé

### Image
Une image aura : 
- id (int)
- file_url (string)
- author (name)
- source_url (string)
- category (Category)
- status (Status)
- creation_date (datetime)