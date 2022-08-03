Pour afficher la liste des valeurs associée avec les labels.

Des cas particuliers sont créés pour afficher les réponses aux choix multiples. Et sur les cases à cocher, la valeur étant au format slug, nous transformons la valeur pour retrouver les espaces.

```php
  <?php foreach($datas as $field => $data): ?>
     <?= $data['label'] ?>
     <?php if($data['value'] !== ""): ?>
         <?php if($data['input'] == 'checkbox-group'): ?>
            <ul>
                <?php foreach( $data['value'] as $item): ?>
                  <li><?= Str::replace($item, '-', ' ') ?></li>
                <?php endforeach ?>
            </ul>

         <?php elseif($data['input'] == 'checkbox'):  ?>
            <?= Str::replace($data['value'], '-', ' ') ?>
         <?php else : ?>
           <?= $data['value'] ?>
         <?php endif; ?>
     <?php else: ?>
          ----
     <?php endif; ?>

 <?php endforeach ?>
```


[Le template par défault](https://github.com/batgithub/Kirby-form-snippets/tree/master/templates/emails) 