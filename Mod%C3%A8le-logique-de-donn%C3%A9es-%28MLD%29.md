```mermaid
classDiagram
    Manager -- User

    class User{
        - idDafl : int
        - usernameDafl : string
        - nameDafl : string
        - passwDafl : string
        - usernameAPI : string
        - passwAPI : string
        - likedUser : Set<User>
        - conversations : Map<User, Conversation>
        
        +like(liked : User)
        +chat(recipient : User, content : String)
    }

    
    class Conversation{
      - messages : List<Message>
      - firstUser : User
      - secondUser : User
      
      +addMessage(User sender,String content)
    }
    
    class Message{
    	- sender : User
        - content : string
    }
    
    class IPersistenceManager{
    	<<interface>>
        
        + search(id : String, password : String) : bool
        + save();
        + load(id : String, password : String) : User
    }
    
    class DataStub{
    	- userDataBase :  List<User>
        
        +createUser(String userName, String name, String password) : User
        +addUserInDatabase(User UsrToAdd)
        +load(String id, String password) : User
        +search(String? id, String? password) : bool
    }
    
    class DataSerializer{
    	
    }
    
    
    class DataBaseAccesser{
    	
    }
    
    
    class ApiManager{
    	
    }
    
    class DataBaseManager{
    	- cache : File
        - id : String
        - password : String
        - pers : IPersistenceManager
        
        +readAccountCacheFile() : User
    }
    
    
    
    User "firstUser" -- "secondUser" Conversation
    Conversation -- User
    Conversation o-- Message
    
    Manager -- DataBaseManager
	Manager -- ApiManager
    
    DataBaseManager -- IPersistenceManager

    IPersistenceManager <|-- DataStub
    IPersistenceManager <|-- DataSerializer
    IPersistenceManager <|-- DataBaseAccesser
    
```

---