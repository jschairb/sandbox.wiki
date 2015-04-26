_This information relates specifically to Neo4j, YMMV for other graph dbs._

A graph database has several types of data:

1. *nodes* - graph data records
1. *relationships* - connections between nodes
1. *properties* - named data values pairs for nodes or relationships
1. *labels* - mechanism to group nodes together

A *node* can have *properties*. A *relationship* can have *properties*. A *label* does not have any *properties*. Similar *nodes* can have different sets of *properties*. *Properties* can be strings, numbers, or booleans.

## Relationships (property graph)

* Relationships always have a direction
* Relationships always have a type
* Relationships form patterns of data
* Relationships are data records
* Relationships can contain properties

## Neo4j Browser

This is a command driven web-based client. Use it for running ad-hoc graph queries or prototype a simply Neo4j-based application. You can export the any query results. It provides visualization mechanisms. It is built on top of the REST API.

### Editor

* `:help`
* edit multi-line with `<shift-enter>`
* execute a query with `<ctrl-enter>`
* `:play intro|concepts`
* `:clear`
