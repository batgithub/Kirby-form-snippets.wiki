
# Input

## Snippet Code

**Dans tempalate**

```php
<?php snippet('form-input', [
    'id'          => '',
    'label'       => '',
]) ?>
```
**Dans config**
```php
"nom" => [
        "input"=>"input",
        "type" => "text",
        "label"=> "Nom",
        "id" => "nom",
        "required" => true,
],
```



## Options disponibles
| Name | obligatoire | default | description 
| --- | --- | --- | ---
| id | ✅   |     | lettre, chiffre, séparation par '-' ou '_'. Ne doit pas contenir d'espace, ni accents, ni caractères spéciaux
| label | ✅ |
| info |  | | texte affiché pour donner plus d'informations
| placeholder |  | `Votre réponse` |
| type | | `text` | [D'autres options dispo](https://www.w3schools.com/html/html_form_input_types.asp) comme : `tel`, `email`, `number`, `url`
| required |  | `false`  | Taille minimum de la réponse en caractères
| pattern |  |   | [Pattern de validation](https://www.w3schools.com/tags/att_input_pattern.asp)
| maxlength |  |   | Taille maximum de la réponse en caractères
| minlength |  |   | Taille minimum de la réponse en caractères

# Textarea

## Code Snippet
**Dans template**

```php
<?php snippet('form-textarea', [
    'id'          => 'message',
    'label'       => 'Message',
]) ?>
```
**Config**
```php
 "projet"=>
    [
        "id" => "projet-probleme",
        "label"=> "Le projet",
        "input"=>"textarea",
        "rows" => "5",
        "required" => true,
    ]
```



## Options disponibles
| Name | obligatoire | default | description 
| --- | --- | --- | ---
| id | ✅   |     | lettre, chiffre, séparation par '-' ou '_'. Ne doit pas contenir d'espace, ni accents, ni caractères spéciaux
| label | ✅ |
| info |  | | texte affiché pour donner plus d'informations
| required |  | `false`  | Taille minimum de la réponse en caractères
| rows |  | | hauteur du champ par défaut 
| maxlength |  |   | Taille maximum de la réponse en caractères
| minlength |  |   | Taille minimum de la réponse en caractères








# Checkbox
## Snippet Code

**Dans tempalate**
```php
<?php snippet('form-checkbox', [
    'id'       => 'cgu',
    'label'       => 'en cochant vous acceptez les cgu',
    'value'       => 'cgu acceptées',
]) ?>
```
**Dans config**
```php
 "cgu"=>
    [
        "id"    => "cgu",
        "label" => "en cochant vous acceptez <a href='https://lien-cgu.fr'>les cgu</a>",
        "input" =>"checkbox",
    ]
```


## Options disponibles
| Name | obligatoire | default | description 
| --- | --- | --- | ---
| id | ✅   |     | lettre, chiffre, séparation par '-' ou '_'. Ne doit pas contenir d'espace, ni accents, ni caractères spéciaux
| name | ✅   |    | utilisé pour lier le label et la case
| label | ✅ | Texte affiché, on peut y mettre du HTML 
| value |  | `label` | valeur envoyée. Si elle n'est pas renseigné elle sera générée à partir du label.
| checked |  |  | `'checked' => true` pour cocher la case par défaut




# Checkbox Group

## Code snippet 

**template**
```php
  <?php snippet('form-checkbox-group', [
    'legend'       => 'Qu\'est ce que vous voulez ?',
    'id'       => 'Checkbox',
    'required'    => false,
    'options'     => [
        [  
            'label'       => 'Checkbox 2 <a href="#">zoeifjzoefijzoeifj</a>',
            'value'       => 'Checkbox ce soir'
        ]
    ]
]) ?>
```

**config**
```php

"motivations-attentes"=>
    [
        "input"=>"checkbox-group",
        'label'       => "Quelles sont vos attentes vis-à-vis de l’accompagnement proposé ?",
        'id'       => 'motivations-attentes',
        'options'     => [
            [  'label'       => 'Formation', ],
            [  'label'       => 'Accompagnement à la propriété intellectuelle', ]
        ]
    ],
```

## Options disponibles
| Name | obligatoire | default | description 
| --- | --- | --- | ---
| id | ✅   |     | lettre, chiffre, séparation par '-' ou '_'. Ne doit pas contenir d'espace, ni accents, ni caractères spéciaux
| legend | ✅   |    | affiché pour décrire la suite de case
| name | ✅ | | identifiant auquel seront reliée les cases
| options | ✅ | | Options dont vous pouvez définir : `label`,`value`et `checked`. Si la `value` n'est pas renseignée elle sera générée à partir du label





# Radio Group
## Code snippet

**template**
```php
  <?php snippet('form-radio-group', [
    'legend'       => 'Est-ce que vous êtes humain ?',
    'id'       => 'humain',
    'required'    => false,
    'options'     => [
        [  
            'label'       => 'Oui je suis humain',
            'value'       => 'oui'
        ],
        [  
            'label'       => 'non je suis un robot',
            'value'       => 'non'
        ]
    ]
]) ?>
```
**config**
```php
 "equipe-experience"=>
    [
        "input"=>"radio-group",
        'label'       => "Un ou plusieurs membres de l’équipe a(ont)-t-il(s) une expérience de la création d’entreprise ?",
        'id'       => 'equipe-experience',
        'options'     => [
            [  
                'label'       => 'oui',
                'value'       => 'oui'
            ],
            [  
                'label'       => 'non',
                'value'       => 'non'
            ]
        ]
    ],
```

## Options disponibles
| Name | obligatoire | default | description 
| --- | --- | --- | ---
| id | ✅   |     | lettre, chiffre, séparation par '-' ou '_'. Ne doit pas contenir d'espace, ni accents, ni caractères spéciaux
| legend | ✅   |    | affiché pour décrire la suite de case
| name | ✅ | | identifiant auquel seront reliée les cases
| options | ✅ | |  Options dont vous pouvez définir : `label`,`value`et `checked`. Si la `value` n'est pas renseignée elle sera générée à partir du label




# Select
## Code snippet

**template**
```php
  <?php snippet('form-select', [
    'label'       => 'Quel est l\'objet de votre message ?',
    'id'       => 'objet',
    'required'    => false,
    'options'     => [
        [  
            'label'       => 'Général',
        ],
        [  
            'label'       => 'Communication',
        ]
    ]
]) ?>
```
**config**
```php
 "sujet"=>
    [
        "input"=>"select",
        'label'       => "Quel est l\'objet de votre message ?",
        'id'       => 'sujet',
        'options'     => [
          [  
            'label'       => 'Général',
          ],
          [  
            'label'       => 'Communication',
          ]
        ]
    ],
```

## Options disponibles
| Name | obligatoire | default | description 
| --- | --- | --- | ---
| id | ✅   |     | lettre, chiffre, séparation par '-' ou '_'. Ne doit pas contenir d'espace, ni accents, ni caractères spéciaux
| label | ✅   |    | label du champ
| multiselect |   |  false  | pour activer la selection multiple
| options | ✅ | |  Options dont vous pouvez définir : `label`,`value`et `selected`. Si la `value` n'est pas renseignée, elle sera générée à partir du label


# Section title
Permets de partitionner un formulaire en section

**template**
```php
<?php snippet('form-section-title', [
    'id' => 'humain',
    'title' => 'Identité,
    'tag' => 'h2'
    ]
]) ?>
```

```php
   "title-1"=>
    [
        "input"=>"section-title",
        "id" => "title-1",
        "title" => "Identité",
        "tag" => 'h2'
    ],
```
## Options disponibles
| Name | obligatoire | default | description 
| --- | --- | --- | ---
| id | ✅   |    | L'id peut servir d'ancre
| tag | ✅ | | tag du titre (h1, h2, h3...)
| title | ✅ | | Titre à afficher 