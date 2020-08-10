#### easy upload

basic sample
```php
<php
namespace app\controllers;

// use upload
use webrium\core\Upload;

class uploadController{

 function getFile(){

   $file = new Upload('file');

   if($file->exsist()){

      // save file in to the storage directory
      $file->toStorage()->save();
   }

  }

}
```