Welcome to the keyValue4j wiki!

to use this package you should     
##### 1- first download the keyvalue4j.jar from [here](https://github.com/nimaj94/keyValue4j/tree/master/keyValue4j) and then add it to your classpath. if you are using an IDE you can simply add it to the project library. then you have to import the classes by adding    
`import com.keyvalue4j.*;`   
##### to your code.   

##### 2- then you have to construct the connection object by using KeyValueAPI constructor. this class has two kind of constructor.   

1. `KeyValueAPI(password,repository)`   
for java beginners this constructor is recommended. it creates data repositories in the current app directory. password is a String and should be between 1 to 32 characters. repository argument is also a String and it specifies name of the repository to store and restore data. for better categorizing you can have as many repositories as you want. these repositories can have different passwords. each KeyValueAPI object only handle one repository.    
2. `KeyValueAPI(password,secondPassword,repository,directory)`     
if you need higher security level this constructor is suitable for you. password is a String and should be between 1 to 32 characters. secondPassword is a String too and should be between 1 to 16 character. it's recommended to use maximum characters counts. you can set directory for your repositories by using directory argument in constructor method. you also have to specify your repository name for current object. for better categorizing you can have as many repositories as you want. these repositories can have different passwords. each KeyValueAPI object only handle one repository.     

##### 3- use the methods     
 **+ `SetObject(key,Object)`**           
this method store intended objects with it's identifiers (key). key is a String and it can be any thing. object can be default Data Types, serializable objects and arrays. if you want to store instances form your own classes you have to extend those classes from Value class. example:   
`public class Student extends Value`      
**+ `GetObject(key)`**           
if you have stored an object, by giving it's key to this method you can restore that object. be aware to cast the returned object to your intended class (type).           
**+ `getAllKeys()`**       
this method return all the keys of the current repository as list of Strings (`List<String>`).    
**+ `remove(key)`**        
it will remove the object associated with the input key.           
**+ `containKey(key)`**       
this method shows whether if the input key is already exist or not, by returning a Boolean variable.     
**+ `removeRepository()`**       
by calling this method the current repository of the connection will be deleted physically.    
**+ `changePassword(oldPass,newPass)`**    
this method helps you to change the password of your repository. first argument is for your current password and second one is for new password. you can use this on both constructor modes and if you used second constructor it only changes the first password.       
**+ `changePassword(oldPass,newPass,oldIV,newIV)`**       
this method helps to change both passwords for your repository. first two arguments use for firs password and second two use for second password. you can use this on both constructor modes and if you used first constructor ,now you can set your second password too.        
#### warning      
because of security concern after using `removeRepository()` , `changePassword(oldPass,newPass)` , `changePassword(oldPass,newPass,oldIV,newIV)` you should reconstruct your connection object. it is recommended to use this methods only if you are programming a repository manager. 
