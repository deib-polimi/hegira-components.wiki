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
A more in-depth explanation on the mappings can be found [here](http://www.modaclouds.eu/wp-content/uploads/2012/09/MODAClouds_D6.6_DataSynchronisationTechniques.pdf)



## Writing the adapter

## Update DatabaseFactory