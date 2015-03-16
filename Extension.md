In order to add support for a new database, the following steps need to be done:
* [Writing the transformers](#1)
* [Writing the adapter](#2)
* [Update the supported database list](#3)
* [Update DatabaseFactory](#4)

## Writing the transformers <a name="1"></a>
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

## Writing the adapter <a name="2"></a>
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
#### Connection and disconnection
The methods `connect` and `disconnect`, as the names suggest, should perform the connection and disconnection from the specific database. They should be called inside a `try-catch-finally` block.

#### Extracting data
The method `toMyModel` should behave as follows:
* Extract the data from the database (according to its API).
* Transform the data into the intermediate meta-model by means of the appropriate transformer.
* Serialize the data using Apache Thrift library (see the other adapters).
* Publish those serialized data into the Task Queue, using the methods contained in the class `TaskQueue.java`.

#### Extracting data to support fault-tolerance, monitoring and data synchronization
The method `toMyModelPartitioned` performs part of the partitioned data migration, and, for each _table_, it should behave as follows:
* Retrieve, from the snapshot, the total number of entities written for this _table_, at the moment the snapshot was computed.
* Calculate the total number of Virtual Data Partitions (VDPs) for this _table_ (by means of the provided utility library, VDPUtils).
* Check whether it is possible to start migrating a VDP (by using the method `canMigrate`, already implemented by the class `AbstractDatabase`), otherwise wait.
* Extract entities VDP per VDP, announcing that the migration for that specific VDP has started.
* Transform the extracted data into the intermediate meta-model, by means of the appropriate transformer, and piggyback the effective number of entities extracted for that VDP. (In case no entities were extracted for that VDP announce that the migration of that VDP has been completed, by using the method `notifyFinishedMigration`, already implemented by the class `AbstractDatabase`).
* Serialize the data using Apache Thrift library (see the other adapters).
* Publish those serialized data into the Task Queue, using the methods contained in the class `TaskQueue.java`.

#### Storing data
The method `fromMyModel` should behave as follows:
* Extract the data from the Task Queue, using the methods contained in the class `TaskQueue.java`.
* De-serialize the data using Apache Thrift library (see the other adapters).
* Transform those data into from the intermediate meta-model towards the destination data-model, by means of the appropriate transformer.
* Persist the transformed data into the target database.
* If it succeeds send an acknowledgement to the Task Queue, otherwise send a negative-acknowledgement.  

#### Storing data to support fault-tolerance, monitoring and data synchronization
The method `fromMyModelPartitioned` performs part of the partitioned data migration.
It behaves exactly as the the non-partitioned method, except for the fact that, after persisting an entity into the target database, it increments a counter relative to that particular VDP by means of the method `updateVDPsCounters`, already implemented by the class `AbstractDatabase`.

## Update the supported database list <a name="3"></a>
Edit the method ```List<String> getSupportedDatabseList()``` contained in file Constants.java:

```java
...
public static final String NEW_DB="NEWDB";
public static List<String> getSupportedDatabseList(){
	...
	list.add(NEW_DB);
	return list;
}
```

## Update DatabaseFactory <a name="4"></a>
The class `DatabaseFactory` is part of the Abstract Factory Pattern, and it instantiates the proper database adapter. Hence, when adding support for a new database (suppose NEWDB), this class needs to be modified as follows:
```java
public class DatabaseFactory {
	...
	public static AbstractDatabase getDatabase(String name, Map<String, String> options){
		switch(name){
			case Constants.NEW_DB:
				return new NEWDB(options);
			...
		}
	}
}
```
