In order to add support for a new database, the following steps need to be done:

## Writing the transformers
A transformer is a method which allows to map a data-model to the intermediate meta-model or viceversa.

For each new database a new Transformer class, containing the two transformers, must be implemented. This class should extend the interface `ITransformer.java`, which looks as follows:
```java
public interface ITransformer<DBModel> {
	public Metamodel toMyModel(DBModel model);
	public DBModel fromMyModel(Metamodel model);
}
```
Two different examples of transformers, one for GAE Datastore and another for Azure Tables, can be found in the repository, under the package `it.polimi.hegira.transformers`.

A more in-depth explanation on the mappings can be found [here](http://www.modaclouds.eu/wp-content/uploads/2012/09/MODAClouds_D6.6_DataSynchronisationTechniques.pdf).

## Writing the adapter
An adapter is a class, specific for each database, which extends the `AbstractDatabase` class. All abstract methods need to be implemented according to the interfaces exposed by each database.

The class `AbstractDatabase` contains the following abstract methods:
```java
public abstract class AbstractDatabase {
	public abstract void connect() throws ConnectException;
	
	public abstract void disconnect();
       
	protected abstract AbstractDatabase fromMyModel(Metamodel mm);
	
	protected abstract AbstractDatabase fromMyModelPartitioned(Metamodel mm);
	
	protected abstract Metamodel toMyModel(AbstractDatabase model);
	
	protected abstract Metamodel toMyModelPartitioned(AbstractDatabase model);

	public abstract List<String> getTableList();
}
``` 
The methods `connect` and `disconnect` will not be discussed since they are specific of each database.

The method `toMyModel` should behave as follows:
* Extract the data from the database (according to its API).
* Transform the data into the intermediate meta-model by means of the appropriate transformer.
* Serialize the data using Apache Thrift library (see the other adapters)
* Publish those serialized data into the Task Queue, using the methods contained in the class `TaskQueue.java`.


## Update DatabaseFactory