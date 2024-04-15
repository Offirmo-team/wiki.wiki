Voir aussi [[REST]], [[API web]]

## Intro
A sort of "backend for frontend"

Official page: https://graphql.org/learn/

```
query HeroNameAndFriends {
  hero {
    name
    friends {
      name
    }
  }
}

query HeroNameAndFriends($episode: Episode = JEDI) {
  hero(episode: $episode) {
    name
    friends {
      name
    }
  }
} + { "episode": "JEDI" }

query HeroComparison($first: Int = 3) {
  leftComparison: hero(episode: EMPIRE) {
    ...comparisonFields
  }
  rightComparison: hero(episode: JEDI) {
    ...comparisonFields
  }
}

fragment comparisonFields on Character {
  name
  friendsConnection(first: $first) {
    totalCount
    edges {
      node {
        name
      }
    }
  }
}
```
Concepts:
* GraphQL =
  1. "query" a query language for your API
  1. "service" a server-side runtime for executing queries using a type system you define for your data. 
* queries https://graphql.org/learn/queries/
  * operation name = optional naming of the query
  * variables
    * variables dictionary = passed along with the query
  * directives
    * `@include(if: Boolean)` Only include this field in the result if the argument is true
    * `@skip(if: Boolean)` Skip this field if the argument is true
* type system
  * scalars https://graphql.org/learn/schema/#scalar-types
    * default `Int` (32, signed) `Float` `String` `Boolean` `ID` (string, not human readable)
    * custom XXX danger! need to be clearly specified: https://scalars.graphql.org/
  * object, "root" object
  * interfaces
  * unions
* fields, sub-selection of fields
* aliases https://graphql.org/learn/queries/#aliases
* fragments https://graphql.org/learn/queries/#fragments
* mutations https://graphql.org/learn/queries/#mutations
* introspection https://graphql.org/learn/introspection/



* https://www.taniarascia.com/introduction-to-graphql/
* https://graphql.guide/
* https://www.graphql.de/blog/scalars-in-depth/
* https://www.howtographql.com/
* ++ Intro + advocacy + demo https://www.compose.com/articles/use-all-the-databases-part-1/
* 2019 https://dev.to/hexrcs/graphql-crash-course-in-10-pics-3b04


Écosystème
* apollo
* client léger https://formidable.com/open-source/urql/
* https://facebook.github.io/relay/
  * demo https://fabric.io/blog/building-fabric-mission-control-with-graphql-and-relay
* https://babel-blade.netlify.com/docs/index.html babel-blade is a babel plugin (or macro) that helps to generate graphql query strings inline and solves the double declaration problem in clientside GraphQL.
* gqless https://gqless.netlify.com/docs/intro/features/


## tosort
* 2019 https://principledgraphql.com/
* https://medium.com/chute-engineering/graphql-in-the-age-of-rest-apis-b10f2bf09bba#.neaum3qc5
  * https://github.com/graphql/graphql-js
  * https://medium.com/chute-engineering/turbine-a1f55d4b7d91#.21937d3o4
* https://dev-blog.apollodata.com/apollo-server-1-0-a-graphql-server-for-all-node-js-frameworks-2b37d3342f7c

