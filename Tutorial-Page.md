Welcome to the keyValue4j wiki!

to use this package you should     
##### 1- first download the keyvalue4j.jar from [here](https://github.com/nimaj94/keyValue4j/tree/master/keyValue4j) and then add it to your classpath. if you are using an IDE you can simply add it to the project library. then you have to import the classes by adding    
    `import com.keyvalue4j.*;`   
##### to your code.   

##### 2- then you have to construct the connection object by using KeyValueAPI constructor. this class has two kind of constructor.   

1. `KeyValueAPI(password,repository)`   
for java beginners this constructor is recommended. it creates data repositories in the current app directory. password is a String and should be between 1 to 32 characters. for better categorizing you can have as many repositories as you want. these repositories can have different passwords. each KeyValueAPI object only handle one repository.
