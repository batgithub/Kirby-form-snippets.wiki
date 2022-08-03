## Présentation générale
Ce plugin kirby permet de créer des formulaires plus facilement.
Il permet de :
- créer un formulaire à partir d'un tableau 
- Récupérer les éléments (règle de validation, liste des inputs) grâce à une [classe](https://github.com/batgithub/Kirby-form-snippets/blob/new-inputs/classes/form.php)
- envoyer un email retournant la totalité des informations entrées dans le formulaire.

Pour la suite :
L'étape suivante serait de créer un block formlulaire permettant à l'utilisateur de pouvoir éditer le formulaire directement depuis l'administration. Je souhaite créer un google form like avec Kirby.


## Comment utiliser

### Fichier de config

Pour ne pas trop charger le fichier de config principal, je vous conseille de créer un fichier de conf par formulaire.
```php
'titreForm' => require_once 'form-candidater.php',
```

### Template
[Créez un template](https://github.com/batgithub/Kirby-form-snippets/wiki/Template---with-config-file) `template/form.php` qui affichera tous les formulaires.

### Controller
[Créez un controller](https://github.com/batgithub/Kirby-form-snippets/wiki/Controller) `controller/form.php` qui s'occupera de récupérer les chanmps du formulaire, contrôler les données et envoyer l'email.

### Blueprint
[Créez un blueprint](https://github.com/batgithub/Kirby-form-snippets/wiki/Blueprint) 'blueprints/pages/form.yml` qui permettra de paramétrer les formulaires (email receveur, selection du bon template de conf).

### Email template 
Un template est déjà présent, il retourne l'ensemble des informations.
Sinon vous pouvez[créez un nouveau template](https://github.com/batgithub/Kirby-form-snippets/wiki/Email-template).
