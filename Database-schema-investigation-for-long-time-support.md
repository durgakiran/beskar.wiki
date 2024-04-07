Since we are going with postgres database, we need to identify proper schema design to support various aspects of the application like authorization, content sharing, document data, document history etc... This would be an epic of spikes to come with high and low level design for database schema.

## Broad requirements for the application
- To be able to version the document and compare the version changes 
- To be able to search the content of the documents
- To be able to restrict the usage and level of rights on each document by the owner
- To be able to do the collaborative editing of the documents.
- To be able to do the usage management by space owners
- To be able to invite people to spaces.
- To be able to publish a document as a blog.

## Database current state
![beskar-erd](https://github.com/durgakiran/beskar/assets/17452039/6e74acab-e781-4eaf-9473-ee78356e28d4)

## Postgres searching capabilities
https://www.crunchydata.com/blog/postgres-full-text-search-a-search-engine-in-a-database
https://dba.stackexchange.com/questions/179598/how-can-i-use-a-full-text-search-on-a-jsonb-column-with-postgres

## postgres json vs jsonb
https://www.dbvis.com/thetable/json-vs-jsonb-in-postgresql-a-complete-comparison/

Eventhough, Jsonb is slow in insertion, it seems it is better data structure can accommodate bigger data structures.


