Exemple d'un `controller` qui automatise la création des règles et la création d'un tableau avec les données entrée dans le formulaire.

À placer dans `/site/controllers/`.

```php
<?php
use Uniform\Form;
use repliq\RepliqForm;
use Kirby\Toolkit\Date;


return function ($page, $pages, $site, $kirby) {  

   
    /* ///////////////////////////////////////////////////
       Construction du formulaire et des règles de validation
    *////////////////////////////////////////////////////
 
    $formBuilderDatas = option($page->formCategory());
    $classForm = new RepliqForm($formBuilderDatas);
    $emailReceiver = esc($page->formEmailReceiver()->toString());
    $formName = $page->title();
    $submitionDate = new Date();
  
    $rules = [];
    foreach($classForm->getRules() as $key => $params):
        $rules[$key] = $params;
    endforeach;



    /* ///////////////////////////////////////////////////
    Traitement des données du formulaire de contact
    *////////////////////////////////////////////////////

    $form = new Form($rules);
    $alert = "";
    $success =  false;
    $emailContact = $site->contact_email()->toString();
    


    if ($success = get('success') && $success = true) {
        $success = true;
    }
    
        
    if ($kirby->request()->is('POST') && get('submit')) {

        $emailSender ='';

        $datas = [];
        
        foreach ($form->data() as $field => $value) {
           
           //get email 
            if( $field == "email"){
                $emailSender = $value;
            }
            
           //build data
            $line = [ 
                "label" =>  esc($formBuilderDatas[$field]['label']),
                "input" => esc($formBuilderDatas[$field]['input']),
                "value" => $value
            ];

            if ( $formBuilderDatas[$field]['input'] !== 'honeypot'){
                array_push($datas, $line);
            }          
           
        }


        try {
            $form->emailAction([
                'template' => 'submition',
                'from' => $emailSender,
                'to' => $emailReceiver,
                'subject' => $site->title()." - ".strtolower($formName).'',
                'data'  => [
                    'datas'=> $datas,
                    'date' => 'le'.$submitionDate->format(' d/m/Y à H:i:s'),
                    'formName' => $formName
                ],
            ]);
        } 
        
        catch(Exception $error) {
            $alert = "🙌 Quelque chose s'est mal passé.";
            kirbylog($error, 'error');
        }
    
        if ($form->success()) {
            kirbyLog("submition success");
            go($page->url().'/?success=true');
        }
        
    }
  

    # Grab the data from the default controller
    $shared = $kirby->controller('site' , compact('page', 'pages', 'site', 'kirby'));

    # Fetch and store the content for the different title tag
    $titleTag = $site->title() . " | ". $page->title();


     # Return the array containing the data that we want to pass to the template
     return a::merge($shared , compact(
        'titleTag',
        'form',
        'alert',
        'success',
        'emailContact',
        'classForm',
    ));
};

```