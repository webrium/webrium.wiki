
### basic sample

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

      if($file->status()==true){
          // Upload Is Done :)
	  return['upload'=>true,'name'=>$file->getFileName()];
       }
       else{
          // Upload Is Failed :(
	  $errors=$file->getErrors();
	  return['upload'=>false,'errors'=>$errors];
	}


   }

  }

}
```


### Methods

* exsist()
> Check for file availability

```php
if($file->exsist()){
  // ...
}
```

***

* toStorage(path[optional])

> Save the file in the storage path

```php
$file->toStorage('profile/image')->save(); 
// save in prj/app/storage/app/profile/image/user.png

// or

$file->toStorage()->save(); 
// save in prj/app/storage/app/user.png

```

***


* path(yourPath)

> You can save the file in the desired path

```php
$file->path(__DIR__.'/')->save();
```

***

* rename(new_name)

> Rename the file

```php
$file
->toStorage()
->rename('NewFileName')
->save();

// prj/app/storage/app/NewFileName.png
```


***

* randomName()
> Create a random name for the file

```php
$file
->toStorage()
->randomName()
->save();

// prj/app/storage/app/f_17272_91363_1597048371.jpg
```
***

* status()
> Restores file upload status.
If the file is uploaded correctly return true else return false

```php
 if( $file->status() ){
   echo 'success';
 }
 else{
   echo 'error';
 }
```


***

* getFileName()
> Get the name of the uploaded file

```php
echo $file->getFileName();

// output : user.png
```

***

* getPath()
> Get saved file path

```php
echo $file->getPath();

// output : prj/app/storage/app/
```

***

* getFullPath()
> Get saved file path and file name

```php
echo $file->getFullPath();

// output : prj/app/storage/app/user.png
```

***

* getSize()
> Get file size

```php
echo $file->getSize();

// output : 5320342 
```

***

* getType()
> Get file type

```php
echo $file->getType();

// output : image/jpeg
```

***

* getExt()
> Get file extension

```php
echo $file->getExt();

// output : jpg
```

***

* maxSize(int)
> Limit the size of incoming files

```php
$file
->toStorage()
->maxSize(1024) // 1 MB
->save();g
```
