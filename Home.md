## Présentation générale
Ce plugin kirby permet de créer des formulaires plus facilement.

- Création d'un formulaire à partir d'un tableau
- [Classe](https://github.com/batgithub/Kirby-form-snippets/blob/new-inputs/classes/form.php) permettant de récupérer les éléments (règle de validation, liste des inputs)
- Un template d'email retournant la totalité des informations entrées dans le formulaire

## Comment utiliser

### Fichier de config

Pour ne pas trop charger le fichier de config principal, je vous conseille de créer un fichier de conf par formulaire.
```php
'titreForm' => require_once 'form-candidater.php',
```

### Affichage du formulaire
[Créez un template](https://github.com/batgithub/Kirby-form-snippets/wiki/Template---with-config-file) `template/form.php` qui affichera tous les formulaires.

### Controller
[Créez un fichier](https://github.com/batgithub/Kirby-form-snippets/wiki/Controller) `controller/form.php` qui s'occupera de récupérer les chanmps du formulaire, contrôler les données et envoyer l'email.

### Blueprint
[Créez un fichier](https://github.com/batgithub/Kirby-form-snippets/wiki/Blueprint) 'blueprints/pages/form.yml` qui permettra de paramétrer les formulaires (email receveur, selection du bon template de conf).
