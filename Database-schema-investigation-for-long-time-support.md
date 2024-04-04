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
