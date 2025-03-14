Rôle de chaque dossier :

    /app/ : Contient le code principal de l'application.
        /Controllers/ : Contient les contrôleurs qui gèrent la logique de l'application et les interactions avec les modèles.
        /Entity/ : Contient les classes qui représentent les entités de l'application (dans ce cas, les personnes).
        /Models/ : Contient les classes qui gèrent les données et la logique métier (comme l'accès aux données).
        /views/ : Contient les fichiers de vue qui définissent comment les données sont présentées à l'utilisateur.

    /util/ : Contient des classes utilitaires qui peuvent être utilisées dans toute l'application, comme la classe de rendu des vues.

    /vendor/ : Dossier créé par Composer qui contient toutes les dépendances de votre projet, y compris le fichier autoload.php qui permet de charger automatiquement les classes.

    /web/ : Contient le point d'entrée de l'application web, généralement un fichier index.php qui gère les requêtes entrantes.

