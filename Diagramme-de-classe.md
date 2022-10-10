```mermaid
classDiagram
    Manager -- User

    class User{
        -Id : int
    }
    
    class Conversation{

    }
    class Message{
    
    }
    
    class IPersistenceMgr{
    	<<interface>>
    }
    
    class DataStub{
    	
    }
    
    class DataSerializer{
    	
    }
    
    
    class DataBaseAccesser{
    	
    }
    
    
    class LinkAccCache{
    	
    }
    
    
    
    User -- Conversation
    Conversation -- User
    Conversation o-- Message
    
    Manager -- IPersistenceMgr
	Manager -- LinkAccCache

    IPersistenceMgr <|-- DataStub
    IPersistenceMgr <|-- DataSerializer
    IPersistenceMgr <|-- DataBaseAccesser
    
```