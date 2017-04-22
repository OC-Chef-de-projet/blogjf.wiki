# Authentification

L'authentification utilise la table **user**
```
CREATE TABLE IF NOT EXISTS `user` (
    `id` int(10) unsigned NOT NULL,
    `login` varchar(50) DEFAULT NULL,
    `password` varchar(255) DEFAULT NULL,
    `role` int(1) DEFAULT NULL,
    `created` datetime DEFAULT NULL,
    `modified` datetime DEFAULT NULL
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=latin1; 
```
Tous les champs ne sont pas utilisés pour le moment.

Le fichier **App/Model/User.php** est le modèle et le fichier **App/Controller/UserController.php** est le contrôleur.
Le fichier **App/View/user/login.ctp** est le formulaire de login au format HTML. Dans le fichier de configuration la variable **salt**, détermine le hachage du mot de passe.

Les redirections après le login ou pour la déconnexion sont gérés dans le contrôleur User.






