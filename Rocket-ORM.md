## TODO

* :white_check_mark: Model relations
* :white_check_mark: test Model relations
* Command : generate:model
* create a global configuration Schema
 * the default connection should exists
* mass insert/update
* Create twig blocks for generators
* Check the connection mode (write/read) and the implementation in core/config
* improve the base query
* model enum constants
* Query custom join condition
* Query::select()
* Query::select() should avoid hydration because of custom select
* test Query::select()
* ~90% code coverage
* refacto SchemaTransformer
* refecto Generator
* global configuration cache

1.1 :
* Query::createSqlQuery() -> custom Hydrator
* Cascading save for relation, only on demand (may loss performance)