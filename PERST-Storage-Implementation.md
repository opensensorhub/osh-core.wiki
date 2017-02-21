## Main Classes

![PERST Storage](http://g.gravizo.com/g?
interface IPersistent {}
interface IModule {}
/**
*@opt all
*/
class BasicStorageImpl implements IModule {
  protected BasicStorageRoot root;
}
/**
*@opt all
*/
class ObsStorageImpl extends BasicStorageImpl {
  protected ObsStorageRoot root;
}
/**
*@opt all
*/
class MultiStorageImpl extends ObsStorageImpl {
  protected MultiStorageRoot root;
}
/**
*@opt all
*@composed 1 - n TimeSeriesImpl
*/
class BasicStorageRoot implements IPersistent {
  protected Index descriptionTimeIndex;
  protected Map dataStores; 
}
/**
*@opt all
*@composed 1 - n ObsSeriesImpl
*/
class ObsStorageRoot extends BasicStorageRoot implements IPersistent {
  protected FeatureStoreImpl featureStore;
}
/**
*@opt all
*@composed 1 - n ObsStorageRoot
*/
class MultiStorageRoot implements IPersistent {
  protected Map obsStores;
}
/**
*@opt all
*/
class TimeSeriesImpl implements IPersistent {
  protected Index recordIndex;
}
/**
*@opt all
*/
class ObsSeriesImpl extends TimeSeriesImpl {
  protected FoiTimesStoreImpl foiTimes;
}
)


## Indexes

There are various indexes used in the different classes listed above.

- Time series (dataStores) are indexed by name (corresponding to record name) in BasicStorageRoot and ObsStorageRoot
- Data records are indexed by time stamp in TimeSeriesImpl (and ObsSeriesImpl) 
- Features of Interest are indexed by ID and geometry in FeatureStoreImpl
- Foi periods are indexed by feature ID in FoiTimesStoreImpl
- Producers (obsStores) are indexed by ID in MultiStorageRoot

## Sequence

#### Time Filtering

Query by record type and time range (only possibility in BasicStorage):

![Time Filtering](http://g.gravizo.com/g?
  @startuml;
  actor "DB Client" as C;
  participant "BasicStorage" as S;
  participant "BasicStorageRoot" as R;
  participant "TimeSeriesImpl" as T;
  C -> S: getRecordIterator\(filter\);
  S -> R: getRecordIterator\(filter\) \(delegate\);
  R -> R: lookup series by name;
  R -> T: getRecordIterator\(filter\);
  T -> T: range query against time stamp index;
  T -> R;
  R -> S;
  S -> C; 
  @enduml;
)

#### FOI Filtering

Query by record type, FOI ID and time range (only possible with ObsStorage):

![Time Filtering](http://g.gravizo.com/g?
  @startuml;
  actor "DB Client" as C;
  participant "ObsStorage" as S;
  participant "ObsStorageRoot" as R;
  participant "ObsSeriesImpl" as T;
  participant "FoiTimesStoreImpl" as F;
  C -> S: getRecordIterator\(filter\);
  S -> R: getRecordIterator\(filter\) \(delegate\);
  R -> R: lookup series by name;
  R -> T: getRecordIterator\(filter\);
  T -> F: getSortedFoiTimes\(feature ids\);
  F -> F: lookup Foi periods;
  F -> T;
  T -> T: trim Foi periods \(+\);
  T -> T: range query against time stamp index \(++\);
  T -> R;
  R -> S;
  S -> C; 
  @enduml;
)

<sup>+ Foi periods are trimmed by applying the intersection operator with the requested time range and ordered temporally</sup><br/>
<sup>++ Range queries are actually done for each period in sequence</sup>

