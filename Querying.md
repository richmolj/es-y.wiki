# 1. Overview
  ## Setup

  The most basic `Search` class:

  ```ts
  import {
    ClassHook,
    Conditions,
    Search
  } from "es-y"

  @ClassHook()
  export class ThronesSearchConditions extends Conditions { }

  @SearchClass()
  export class ThronesSearch extends Search {
    static host = "http://localhost:9200"
    static index = "game-of-thrones"
    static conditionsClass = ThronesSearchConditions
    filters!: ThronesSearchConditions
    queries!: ThronesSearchConditions
  }
  ```

  You can inherit searches to share common configuration. Since all searches in your application likely hit the same Elasticsearch cluster, it's a best practice to define an `ApplicationSearch` like so:

  ```ts
  class ApplicationSearch extends Search {
    static host = 'http://localhost:9200'
  }

  class ThronesSearch extends ApplicationSearch {
    // no need to define 'host' here
  }
  ```

  ## Basic Queries

  The above setup gives us basic functionality:

  ```ts
  // Query Elasticsearch
  const search = new ThronesSearch()
  await search.execute()
  search.results // => [{ name: "Ned Stark", ...}, { ... }]

  // Sort
  const search = new ThronesSearch()
  search.sort = [{ att: "name", dir: "desc" }]
  await search.execute()

  // Paginate
  const search = new ThronesSearch()
  search.page.number = 2
  search.page.size = 5
  await search.execute()

  // Total count
  await search.execute()
  search.total // 1,200,875

  // Simple keyword search across all fields
  search.queries.keywords.eq("winter")
  ```

  `keywords` here comes out-of-the-box, but for more specific queries you'll need to head to the [Conditions section](https://github.com/richmolj/es-y/wiki/Querying#condition-types).

  ## Direct Assignment vs Constructor

  Everything you see above - in fact, everything you see in this documentation - can be accomplished by passing the equivalent POJO to the constructor:

  ```ts
  const search = new ThronesSearch({
    queries: { keywords: { eq: "winter" } },
    sort: [{ att: "name", dir: "desc" }],
    page: { number: 2, size: 5 }
  })
  await search.execute()
  ```

  Typically the best practice is to use direct assignment when coding at a low-level, but the constructor approach for satisfying API requests.

  ## Filters vs Queries

  Elasticsearch [has the concepts](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-filter-context.html) of `filters` and `queries`. The main difference? `queries` affect the relevancy score, `filters` do not. You typically want `queries` for a keyword search bar, `filters` for everything else. `queries` and `filters` are both referred to as "conditions".

  Anything you can do with `queries`, you can do with `filters`:

  ```ts
  search.queries.keywords.eq("winter")
  search.filters.keywords.eq("winter")
  ```

# Conditions

   Conditions live - surprisingly enough - in a `Conditions` class!

   ```ts
   @ClassHook()
   export class ThronesSearchConditions extends Conditions {
     name = new KeywordCondition<this>("name", this)
   }
   ```

   We can now use these conditions in either `queries` or `filters`:

   ```ts
   search.filters.name.eq("Ned Stark")
   search.queries.name.eq("Ned Stark")
   ```

   Occasionally, you might find that your API and code want to refer to a name that doesn't match the underlying elastic index - maybe you have [special logic](https://github.com/richmolj/es-y/wiki/Querying#transforms) that fires and want to be explicit about it. In this case use the "left hand side" for the proper name, and the "right hand side" for the underlying elastic field:

   ```ts
   @ClassHook()
   export class ThronesSearchConditions extends Conditions {
     mySpecialName = new KeywordCondition<this>("name", this)
   }
   ```

   ```ts
   search.filters.mySpecialName.eq("Ned Stark")
   ```

   ### Keyword

   The [Elasticsearch Keyword field](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/keyword.html#keyword-field-type) is used for structured content such as IDs, email addresses, hostnames, status codes, zip codes, or tags. Think "exact match".

   ```ts
   class ThronesConditions extends Conditions {
     name = new KeywordCondition<this>("name")
   }
   ```

   ```ts
   search.filters.name.eq("Ned Stark")
   ```

   `Keyword` also supports prefix queries:

   ```ts
   search.filters.name.prefix("Ne")
   ```

   ### Text

   The [Elasticsearch Text field](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/text.html) is used for full-text values, such as the body of an email or the description of a product. Think "fuzzy match".

   ```ts
   class ThronesConditions extends Conditions {
     quote = new TextCondition<this>("quote", this)
   }
   ```

   ```ts
   search.filters.quote.match("winter")
   ```

   `Keyword` also supports phrase matching:

   ```ts
   search.filters.quote.matchPhrase("winter is coming")
   ```

   ### Numeric

   The [Elasticsearch Numeric field](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/number.html) is used for, you know, numbers.

   ```ts
   class ThronesConditions extends Conditions {
     goldAmount = new NumericCondition<this>("gold", this)
   }
   ```

   ```ts
   // Exact match
   search.filters.goldAmount.eq(100)

   // Greater than, Less than
   search.filters.gt(100).lt(200)

   // Great than or equal to, Less than or equal to
   search.filters.gte(100).lte(200)
   ```

   ### Date

   The [Elasticsearch Date field](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/date.html) is used for, you know, dates. It supports the same operations as `Numeric`, passing a date string:

   ```ts
   // Exact match
   search.filters.createdAt.eq("2020-12-01")

   // Greater than, Less than
   search.filters.gt("2020-12-01").lt("2020-12-10")

   // Great than or equal to, Less than or equal to
   search.filters.gte("2020-12-01").lte("2020-12-10")
   ```

   Dates also have a `pastFiscalYears` helper. This is doing a simple `gte`/`lte` search, but serves as a convenience method. It's also nice if you're working with a separate, non-programmer stakeholder than can provide you a query without code overhead:

   ```ts
    search.filters.createdAt.pastFiscalYears(5)

    // Equivalent to something like
    // const gte = `${startYear}-10-01T00:00:00.0`
    // const lte = `${endYear}-09-30T23:59:59.999`
    // search.gte(gte).lte(lte)
   ```

   ### Passing options

   The above sections all link to Elasticsearch documentation where you'll see a number of advanced query options for each field type. These can be passed as the second argument to the operator (camelized because javascript). For example:

   ```ts
   // We only need to match two of these words
   search.filters.quote.match("winter burn alive", { minimumShouldMatch: 2 })
   ```


# AND/OR/NOT

### How does the library support complex, nested filtering with `AND`, `OR`, and `NOT`?

Let's pretend we are building a personal advanced search for your Netflix account.

Imagine that Netflix's entire library of content is our search index.

```ts
const search = new NetflixContent()
```

Let's start with some top-level conditions for our search:

* TV shows
* Rating higher than 8

On the query below, the `and` is implicit. Here, we are telling the index to give us all content that is both a TV show **and** has a rating greater than 8.

```ts
search.filters.type.eq('tv')
search.filters.rating.gt(8)
```

What if I wanted to get a bit more granular based on the `type` of content. If I wanted TV shows, movies, and documentaries and each of those types with a specific rating condition. My query gets a bit more complex:

```ts
search.filters.type
  .eq('tv').and.rating.gt(8)
  .or('film').and.rating.gt(5)
  .or('documentary').and.rating.gt(9)
```
Any TV shows must be rated higher than 8, movies must be rated higher than 5 and documentaries must be rated higher than 9.

Cool. 

But also, Meryl Streep is my favorite actress, so I need all of her content to show up in my search results, regardless of their `type` or `rating`.

```ts
search.filters.type
  .eq('tv').and.rating.gt(8)
  .or('film').and.rating.gt(5)
  .or('documentary').and.rating.gt(9)
search.filters.or.actor.eq('Meryl Streep')
```
Notice we added a new "top level" `actor` condition here.

I realized my search was returning content in the 'horror' `genre`. We're scaredy cats, so lets exclude those.

```ts
search.filters.contentType
  .eq('tv').and.rating.gt(8)
  .or('film').and.rating.gt(5)
  .or('documentary').and.rating.gt(9)
search.filters.or.actor.eq('Meryl Streep')
search.filters.not.genre.eq('horror')
```

Our final query here should return any TV shows will a `rating` higher than 8, movies with a `rating` higher than 5 and documentaries with a `rating` higher than 9; content of **any** type starring Meryl Streep and **nothing** that falls within the 'horror' `genre`.

## Deep Dive
The search client can support deeply nested queries/filters with infinite complexity.

Now that we understand the basics. Let's dive a bit deep into how the interface determines the "order of operations." 

//TODO explain order of operations


# Transforms

  Sometimes we need to transform query values before sending to Elasticsearch. For instance, maybe we think in dollars but the index stores values in cents:

```ts
// in the Conditions class
goldAmount = new NumericCondition<this>("gold", this, {
  transforms: [
    (amount: number) => amount * 100
  ]
})
```

```ts
search.filters.goldAmount.eq(1)
```

Would actually send `100` to Elasticsearch. Just make sure to `return` the altered value in your transformation function.

Transforms can be chained together. This is useful when we want to reuse transforms. Let's say multiple conditions need this dollars-to-cents conversion, but just one field wants to take that cents value and convert to bitcoin (the Seven Kingdoms were super into bitcoin).

```ts
function toCents(amount: number) {
  return amount * 100
}

async function toBitcoin(amount: number) {
  const exchangeRate = await getBitcoinExchangeRate()
  return exchangeRate * amount
}

goldAmount = new NumericCondition<this>("gold", this, {
  transforms: [toCents]
})

bitcoinAmount = new NumericCondition<this>("bitcoin", this, {
  transforms: [toCents, toBitcoin]
})
```

If we passed `1` to our query, it would first be multiplied by `100`, then that cents value would be multiplied by the bitcoin exchange rate.

Finally, you also have access to the `Condition` instance we're transforming. This can be useful to apply AND/OR/NOT logic. For instance, let's say we have a number of dates - when the character last spoke, last fought, last burned someone alive, etc. But we want to query the last time ***anything*** happened:

```ts
lastActionDate = new DateCondition<this>("created_at", this, {
  transforms: [
    (value: string, condition: DateCondition<this>) {
      condition.or.lastSpoke.value = value
      condition.or.lastFought.value = value
      condition.or.lastBurnedSomeoneAlive.value = value
    }
  ]
})
```

# Advanced
  ### Boosting
  ElasticSearch provides various ways to create a weight of search parameters. The weight makes up the part of the similarity calculation that is independent of the document being scored, and so can be built upfront and cached.
  * Field boosting
    * [Field boosting tests](https://github.com/richmolj/es-y/blob/master/test/integration/boosting.test.ts#L31-L81)
    * Field boosting is the simplest option for search parameter weight. [Boost operator](https://www.elastic.co/guide/en/elasticsearch/reference/7.4/query-dsl-query-string-query.html#_boosting) (caret ^) is available to make one term more relevant than another. For instance, if we want to find all documents about bio, but we are especially interested in quick bio: 
      * Via constructor
        ```
          const search = new Search({
            queries: {
              keywords: {
                eq: "burn",
                fields: ['quote', 'bio^5']
              }
            }
          })
        ```
      * Via direct assignment
        ```
          search.queries.keywords.eq('burn', {
            fields: ['quote', 'bio^5']
          })
        ```
      The default boost value is 1 but can be any positive floating-point number. Boosts between 0 and 1 reduce relevance. 

  * Clause boosting
    * [Clause boosting tests](https://github.com/richmolj/es-y/blob/master/test/integration/boosting.test.ts#L83-L513)
    * Clause boosting can be used for controlling boosts on individual parameters with various clauses. Queries that contain multiple terms calculate a separate weight for each term. Individual fields can be boosted automatically at query time, with [the boost parameter](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-boost.html)
      * Via constructor
        ```
          const search = new Search({
            queries: {
              name: {
                eq: "foo"
              },
              or: {
                name: {
                  eq: "bar",
                  boost: 5
                }
              }
            }
          })
        ```
      * Via direct assignment
        ```
          search.queries.keywords.eq('foo')
          search.queries.or.keywords.eq('bar', { boost: 5 })
        ```

  ### Scripting
  // saveScript/delete/find? (caching)  
  Scripting can be used for more advanced level of controlling a weight of parameters with a custom score.
  * [Scripting tests](https://github.com/richmolj/es-y/blob/master/test/integration/scripting.test.ts)
  * [Script query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-script-query.html) filters documents based on a provided script, and return the results that match with the script. Script parameter contains a script to run as a query and must return a boolean value.
    * Via constructor
      ```
        const search = new Search({
          scriptQuery: {
            id: "foo",
            params: {
              ratingGt: 100
            }
          }
        })
      ```
    * Via direct assignment
      ```
        search.filters.quote.match("burn")
        search.scriptQuery({ id: 'foo', params: { ratingGt: 100 }})
      ```

  * [Script scoring](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-script-score-query.html) uses a script to provide a custom score by evaluations of custom expressions.  
    * Required parameters
      * query: (Required, query object) used to return documents.
      * script: (Required, script object) used to compute the score of documents returned by the query.
      * Via constructor
        ```
          const search = new Search({
            scriptScore: {
              id: 'bar',
              params: {
                ratingGt: 100
              }
            }
          })
        ```
      * Via direct assignment
        ```
          search.filters.quote.match("burn")
          search.scriptScore({ id: 'bar', params: { ratingGt: 100 }})
        ```
    * For advances script, Elasticsearch provides various [Predefined functions](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-script-score-query.html#script-score-predefined-functions).
    * Script scoring might have performance issues when it queries searches on large data (such as old/closed solicitations). See [Faster alternatives](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-script-score-query.html#script-score-faster-alt) for possible solutions.

  ### Nested Conditions
    WIP
  * [tests](https://github.com/richmolj/es-y/blob/master/test/integration/nesting.test.ts)
  * [Nested query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-nested-query.html#multi-level-nested-query-ex) allows to query nested objects. The query is executed against the nested objects as if they were indexed as separate documentation. If an object matches the search, the nested query returns the root parent document. To use the nested query, your index must include a nested field mapping.  
    ```
      Search.persist({
        id: 3,
        bio: "foo",
        skills: [
          {
            name: 'other',
            description: 'other'
          },
          {
            name: 'baking',
            description: 'baking baking baking baking baking allthetime',
          },
          {
            note: "bakers gonna be baking"
          }
        ]
      }

      // Exmample query
      search.queries.skills.keywords.eq("baking", { fields: ['skills.description']})

      // Via contructor
      const search = new Search({
        queries: {
          skills: {
            keywords: {
              eq: "baking",
              fields: ['skills.description']
            }
          }
        }
      })
    ```
    * For [Multi-level nested queries](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-nested-query.html#multi-level-nested-query-ex), first you need an index that has nested fields. Nested query functionality can be varied in following situations:
      * combine with non-nested conditions
        ```
          search.queries.keywords.eq("foo")
          search.queries.skills.keywords.eq("baking")
        ```
      * query alongside filters
        ```
          search.filters.bio.match("foo")
          search.queries.skills.keywords.eq("baking")
        ```
      * fully query underlying fields
        ```
          search.filters.skills.not.description.match("cakes")
          search.queries.skills.or.name.eq("knives")
          search.queries.skills.description.match("baking")
        ```
    * complex nesting
      * top-level OR/AND/NOT
      * OR/AND/OR NOT within the condition
    * scoreMode
    * highlighting
  * Sorting/paginating nested results


  ### Source filtering

   * [tests](https://github.com/richmolj/es-y/blob/master/test/integration/source-filtering.test.ts)

  When executing a search, the original search object contents is returned in the `_.source` field. To decrease the overhead and control what you want to return, you can include and exclude fields using source filtering.

Options:
  * `excludes`
  * `includes`
  * `onlyHighlights`

```ts
{
  id: 1,
  name: "Daenerys Targaryen"
  bio: "And I swear this. If you ever betray me, I’ll burn you alive",
  skills: [
    {
      name: "commander",
      description: "Command an army of soldiers and unleash the fury of her dragons.",
    },
  ],
}

const search = new ThronesSearch()
search.sourceFields({ excludes: ['bio'] })
await search.execute()
```
Response:
```ts

const temp = [{
  skills: [{
    name: "commander", 
    description: "Command an army of soldiers and unleash the fury of her dragons."
  },
  {
    name: "conquer", 
    description: "Uses her army to take over kingdoms and free people from servitude"
  }],
  id: 1
}]
```

Lets say Daenerys had many other skills that were not related to commanding an army and would not match any highlights on the term 'command' for the query above. The response would return highlights for the skill dragons, but it would also contain the additional skills for Daenerys. To omit these fields, use the source field `OnlyHighlights` to return only the documents that have matched highlights. 

```ts
search.queries.skills.keywords.eq('command')
search.sourceFields({ onlyHighlights: ['skills'] })
search.highlight('skills.description')
```
Response:

```ts
skills: [{
  name: "dragons",
  description: "Command an army of soldiers and unleash the fury of her dragons.",
  _highlights: { description: ["<em>Command</em> an"] },
  _meta: { _score: 0.2876821 }}]}
```