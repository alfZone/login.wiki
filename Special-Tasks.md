# Update google photo in database

If you want to keep photos of users in the database, you can implement a special function.

## 1. Update the Users class

Add a line:

`"photoUpdate" => 'UPDATE **yourTableUsers** SET **yourPhotoField** = :photo WHERE id = :id AND (**yourPhotoField** <> :photo)'`  

in `public $instrucaoSQL = array` 

## 2. Change ControllerUser

To update the user image to the google account image, you need to uncomment 5 lines in getAthentication()

```public function getAutentication(){
    $aut=new Authentication();
    $aut->getAuthentication();
    //uncomment the next 5 lines for update google photo on database
    if ($aut->isLoged()){
      $p['id']=$aut->getIdUser();
      $p['photo']=$aut->getPhoto();
      $update=new Users("photoUpdate",$p);
    }
    
    echo $aut->webService();
 	}
```

## 3. Change class Authentication

Be shower that Authentication class have the method 

`//get session varible photo  public function getPhoto(){ return $_SESSION['foto']; }` 

## 4. LayerDB

Be shower that you have the last version of LayerDB.php class.