## Lister les inputs depuis le controllers
```php
<?php foreach( $classForm->getInputs() as $input): ?>
    <?= $input ?>
<?php endforeach ?>
```

## Lister les messages d'erreurs
```php
<?php if(empty($form->error('website')) == false): ?>
  <?php snippet('form-card', [
      'text' => implode('<br>', $form->error('website')),
      'class' => 'error'
  ]) ?>
<?php endif; ?>
```

## Formulaire complet
```PHP
 <form method="post" action="<?= $page->url() ?>">
        <?php if(empty($form->error('website')) == false): ?>
            <?php snippet('form-card', [
                'text' => implode('<br>', $form->error('website')),
                'class' => 'error'
            ]) ?>
        <?php endif; ?>
        <?php snippet('form-honeypot', ['name' => 'website']) ?>
        <?php echo csrf_field(); ?>

        <?php foreach( $classForm->getInputs() as $input): ?>
            <?= $input ?>
        <?php endforeach ?>

      <input type="submit"  name="submit"  value="Envoyer">
 </form>
```


