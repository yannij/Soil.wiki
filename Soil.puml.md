```
@startuml
Title: Soil

map aSoilControlFile {
 currentDatabaseVersion => 0
 databaseFormatVersion => 1
 applicationVersion => 1
 soil => aSoil
 semaphore => aSemaphore
}

map aSoilObjectRepository {
 soil => aSoil
 metaSegment => aSoilObjectSegment (id=0)
 segments => aSoilObjectSegment
}

map aSoilBehaviorRegistry {
 soil => aSoil
 index => aSoilSkipList
 versions => Dictionary new
}

map aSoilDatabaseJournal {
 soil => aSoil
 transactionJournals => aSoilMemoryDatabaseJournal
}

map aSoilNotificationHandler {
}

map aSoilSetup {
 fsyncEnabled => true
}

map aSoil {
 path => "/abc" asFileReference
 semaphore => aSemaphore
 serializerClass => SoilSerializer class
 materializerClass => SoilMaterializer class
 setup *--> aSoilSetup
 control *--> aSoilControlFile
 objectRepository *--> aSoilObjectRepository
 behaviorRegistry *--> aSoilBehaviorRegistry
 journal *--> aSoilDatabaseJournal
 notificationHandler *--> aSoilNotificationHandler
}
@enduml
```