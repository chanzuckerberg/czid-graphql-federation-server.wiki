Full process of keeping graphQL schemas in sync across NextGen, GraphQL Federation, and the CZ ID web app is documented [here](https://docs.google.com/document/d/1aKsAi38tWT8hJhdbKAY62AniUVcUz9IrzVF8mv9TH_Y/edit).

If there have been changes to the Entities or Workflows schemas in the [NextGen Platformics repo](https://github.com/chanzuckerberg/czid-platformics/tree/main), the GraphQL Federation code also needs to be updated to reflect those changes.
* Pull changes from Platformics repo so it is up to datae
* Update the source files in the GraphQL fed repo
  * Copy the [Entities graphQL schema file](https://github.com/chanzuckerberg/czid-platformics/blob/main/entities/api/schema.graphql); overwrite the [fed server’s entities source file](https://github.com/chanzuckerberg/czid-graphql-federation-server/blob/main/sources/nextgen-entities-schema.graphql)
  * Copy the [Workflows graphQL schema file](https://github.com/chanzuckerberg/czid-platformics/blob/main/workflows/api/schema.graphql); overwrite the fed server’s [workflows source file](https://github.com/chanzuckerberg/czid-graphql-federation-server/blob/main/sources/nextgen-workflows-schema.graphql)
* Update the snapshot with `make update-schema-snapshot`
* Make a PR and merge in your changes