```
@startuml
Title: SoilObjectRepository

map SoilObjectIndexFile_0 {
 stream => SoilLockableStream path: self path
 mutex => Mutex new
 segment => segment0
 currentLastObjectIndex => 0
}

map SoilObjectFile_0 {
 stream => SoilLockableStream path: self path
 mutex => Mutex new
 segment => segment0
}

map SoilObjectIndexManager_0 {
 indexes => Dictionary new
 semaphore => Semaphore forMutualExclusion
 segment => segment0
}

map "SoilObjectSegment::segment0" as segment0 {
 id => 0
 objectRepository => aSoilObjectRepository
 indexFile *--> SoilObjectIndexFile_0
 objectFile *--> SoilObjectFile_0
 indexManager *--> SoilObjectIndexManager_0
}

map SoilObjectIndexFile_1 {
 stream => SoilLockableStream path: self path
 mutex => Mutex new
 segment => segment1
 currentLastObjectIndex => 0
}

map SoilObjectFile_1 {
 stream => SoilLockableStream path: self path
 mutex => Mutex new
 segment => segment1
}

map SoilObjectIndexManager_1 {
 indexes => Dictionary new
 semaphore => Semaphore forMutualExclusion
 segment => segment1
}

map "SoilObjectSegment::segment1" as segment1 {
 id => 1
 objectRepository => aSoilObjectRepository
 indexFile *--> SoilObjectIndexFile_1
 objectFile *--> SoilObjectFile_1
 indexManager *--> SoilObjectIndexManager_1
}

map "SoilObjectSegment::segment2" as segment2 {
}

map segments {
 1 *---> segment1
 2 *---> segment2
}

map aSoilObjectRepository {
 soil => aSoil
 metaSegment *--> segment0
 segments *--> segments
}
@enduml
```