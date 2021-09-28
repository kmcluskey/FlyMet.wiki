If FlyBase identifiers have been updated then the following two files should be updated to the latest version
```
$ Update FlyAtlas2_Alltissues_Allgenes.csv and flyatlas_data.csv
$ Update Reactome DB
```
* Download the latest version of the reactome db: https://reactome.org/download/current/reactome.graphdb.tgz
* Extract the reactome.graph.db after downloading.
* Move or rename current reactome.graph.db
* Move reactome.graph.db folder to /path/to/neo4j/data/databases/ 
  * here: ~/neo4j-community-3.5.14/data/databases
```

* Stop Neo4j  ./path/to/neo4j/bin/neo4j stop
* Start Neo4j  ./path/to/neo4j/bin/neo4j start
* Uncomment all  #cache.delete('ap_' + a_id) in multi_omics.py and rerun (put comments back afterwards)
* Delete all django-cache as the gene-data is stored as a cache
* Remember neoj4 passwords are stored in .bash_profile and you can log on to check files here: http://localhost:7474/browser/

Use  python manage.py runscript test_mapping to check 
```
```