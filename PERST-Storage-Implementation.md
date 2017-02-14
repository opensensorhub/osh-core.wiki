Observation Storage

![PERST Storage](http://g.gravizo.com/g?
/**
*@opt all
*/
class BasicStorageImpl {
  protected Persistent root;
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
class BasicStorageRoot {
  protected Index descriptionTimeIndex;
  protected Map dataStores; 
}
/**
*@opt all
*@composed 1 - n ObsSeriesImpl
*/
class ObsStorageRoot extends BasicStorageRoot {
  protected FeatureStoreImpl featureStore;
}
/**
*@opt all
*@composed 1 - n ObsStorageRoot
*/
class MultiStorageRoot {
  protected Map obsStores;
}/**
*@opt all
*/
class TimeSeriesImpl {  
}
)
