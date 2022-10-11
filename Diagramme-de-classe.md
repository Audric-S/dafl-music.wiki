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
        
        +like(liked : User)
        +chat(recipient : User, content : String)
    }
    
    class Conversation{
      - messages : List<Message>;
    }
    
    class Message{
    	- sender : User
        - content : string
    }
    
    class IPersistenceManager{
    	<<interface>>
    }
    
    class DataStub{
    	
    }
    
    class DataSerializer{
    	
    }
    
    
    class DataBaseAccesser{
    	
    }
    
    
    class ApiManager{
    	
    }
    
    class DataBaseManager{
    	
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