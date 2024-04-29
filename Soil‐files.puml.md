```
@startuml
Title: Database Directory & Files
left to right direction

folder /abc {
 file /abc/control {
 }
 folder /abc/segments {
  folder /abc/segments/0 {
   file /abc/segments/0/index {
   }
   file /abc/segments/0/objects {
   }
   folder /abc/segments/0/indexes {
    file id1index as "/abc/segments/0/indexes/indexId1.index" {
    }
    file id2index as "/abc/segments/0/indexes/indexId2.index" {
    }
   }
  }
  folder /abc/segments/1 {
   file /abc/segments/1/index {
   }
   file /abc/segments/1/objects {
   }
   folder /abc/segments/1/indexes {
    file id11index as "/abc/segments/1/indexes/indexId11.index" {
    }
    file id12index as "/abc/segments/1/indexes/indexId12.index" {
    }
   }
  }
 }
 folder /abc/journal {
  file /abc/journal/0000000000 {
  }
  file /abc/journal/0000000001 {
  }
 }
}
@enduml
```