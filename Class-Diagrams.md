# Class Diagrams

## Soil-Core-Files Class Diagram
![image](https://github.com/yannij/Soil/assets/12106900/75ecbfdb-ed81-4bd1-aa36-6b68a6301573)

## puml
### Soil-Core-Files Class Diagram
```
@startuml
Title: Soil-Core-Files Class Diagram

class SoilBinaryFile {
 stream : SoilLockableStream
}
class SoilControlFile {
 databaseFormatVersion : integer
 applicationVersion : integer
 currentDatabaseVersion : integer
 semaphore : Semaphore
 soil : Soil
}
class SoilSegmentFile {
 segment : SoilObjectSegment
 mutex : Mutex
}
class SoilObjectFile {
}
class SoilObjectIndexFile {
 currentLastObjectIndex : integer
}

SoilBinaryFile <|-- SoilControlFile
SoilBinaryFile <|-- SoilSegmentFile
SoilSegmentFile <|-- SoilObjectFile
SoilSegmentFile <|-- SoilObjectIndexFile
@enduml
```