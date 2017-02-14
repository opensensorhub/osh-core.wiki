PERST Storage Classes

![PERST Storage](http://g.gravizo.com/g?
interface IPersistent {}
interface IModule {}
/**
*@opt all
*/
class BasicStorageImpl implements IModule {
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
class TimeSeriesImpl implements IPersistent {}
class ObsSeriesImpl implements IPersistent {}
)
