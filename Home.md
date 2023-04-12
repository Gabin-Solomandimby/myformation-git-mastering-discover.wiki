Welcome to the myformation-git-mastering-discover wiki!
En cas d’erreur du premier PUSH vers GitHub
Dans le ca où vous avez la malchance de tomber sur ce message d’erreur sur votre console lorsque vous essayez d’utiliser  git push: ![git push]("C:\Users\sorajaon\Pictures\Screenshots\git-push.png")

$ git push --set-upstream origin main
remote: Support for password authentication was removed on August 13, 2021.
remote: Please see https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories#cloning-with-https-urls for information on currently recommended modes of authentication.
fatal: Authentication failed for 'https://github.com/Gabin-Solomandimby/myformation-git-mastering-discover/'

Pas de panique, rien n'est insoluble comme problème surtout en informatique. Commençons par traduire juste la partie qui nous intéresse :  "La prise en charge de l'authentification par mot de passe a été supprimée le 13 août 2021.” 

En gros si je résume, GitHub a apporté des modifications à l'authentification par mot de passe depuis précisément le 13 août 2021. Si vous essayez d'accéder à Git par nom d'utilisateur et mot de passe, cela ne vous le permet pas. Utilisez donc un jeton d'accès personnel au lieu d'un mot de passe pour accéder à Git partout.

Pour Windows, ces étapes simples peuvent résoudre votre problème
1. Aller dans les paramètres de votre compte GitHub
2. Cliquer sur Paramètre du développeur dans le menu latérale gauche
3. Sélectionner Accès personnel
4. Choisissez Jeton (classique)
5. Générer un jeton avec les autorisations données en exemple
6. Point finale, vous avez votre jeton et maintenant  git push dans votre référentiel Git

NB: Assurez-vous de copier votre jeton d'accès personnel au moment de sa génération. Vous ne pourrez plus le revoir !

Une solution rapide pour les utilisateurs de Windows serait:
D'ouvrir le Gestionnaire d’identification (Credential Manager) et supprimer simplement les informations déjà enregistrées pour Git: [https://github](about:blank)
et y ajouter le nouveau jeton qu’on vient de générer dans le champ Mot de passe.

Une autre solution simple en une seule commande pour ceux qui veulent utiliser leur [clé SSH ajoutée au compte GitHub](https://docs.google.com/document/d/1j_3y4DEIecGVBsyQzUv3-zw__uNtJYbNo_aZiYPxaCY/edit#heading=h.i66qmjosg346).
**Prérequi**:
avoir fait la partie création d’une clé SSH et l’ajout de clé SSH dans GitHub;
**Après l’échec du push, procédez comme suit:**

Voici le résultat dans ma console Bash:


Si je décortique un peux ce que l’on voie dans la console ci-dessus:
{project_name} → myformation-git-mastering-discover
{user_id} → Gabin-Solomandimby
{branch_name} → main
Maintenant en suivant ces différentes étapes, j’espère que vous aussi serez en mesure de faire push dans votre repository GitHub distant.


