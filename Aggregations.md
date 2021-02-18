Aggregations
============

Aggregations are useful for statistics, often *grouped* statistics. If you're answering a questions like "what is the average salary of everyone with the title 'Alchemist'?" or "what is the total gold amount for southern kingdoms, broken down over the last five years?", you want aggregations.

In the following sections note that instead of referencing `search.filters` or `search.queries`, we build an aggregation off of `search.aggs`. Instead of referencing `search.results`, we reference `search.aggResults`.

Calculations
============

Each type of aggregation can perform *calculations* - count, sum, average, etc. If we wanted to get the average rating of all characters:

```ts
const search = new ThronesSearch()
search.aggs.avg("rating")
await search.execute()
search.aggResults // => { avg_rating: 100 }
```

These can be chained together:

```ts
const search = new ThronesSearch()
search.aggs.avg("rating").sum("age")
await search.execute()
search.aggResults // => { avg_rating: 100, sum_age: 90312 }
```

We currently support `avg` and `sum`, `count` will often come back as a default but there's an explicit [valueCount](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-metrics-valuecount-aggregation.html) as well.

Terms
=====

From the [elastic docs](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-terms-aggregation.html):

> A multi-bucket value source based aggregation where buckets are dynamically built - one per unique value.)

So let's say we have millions of people in Thrones-world, and we want to see how many people are of each occupation:

```ts
const search = new ThronesSearch()
search.aggs.terms('occupation')
await search.execute()
search.aggResults // =>
// {
//   title: [
//     { key: "Alchemist", count: 200 },
//     { key: "Barkeep", count: 1900 },
//     { key: "Warden of the North", count: 1 }
//     ... etc ...
//   ]
// }
```

We can limit the number of buckets returned:

```ts
search.aggs.terms("occupation", { size: 2 })
```

And also order the results:

```ts
search.aggs.terms("occupation").order("sum", "rating", "desc")
```

It is possible to only return terms that match more than a configured number of hits using the [minDocCount option](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-terms-aggregation.html#_minimum_document_count_4):

```ts
search.aggs.terms("occupation", { minDocCount: 2 })
```

We also support [include/exclude options](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-terms-aggregation.html#_filtering_values_with_regular_expressions_2). For instance, maybe we only want to see Wardens of any region:

```ts
search.aggs.terms("occupation", { include: "Warden of the .*" })
```

You can also customize the attribute in the response:

```ts
search.aggs.terms("top_occupations", { field: "occupation" })
search.aggResults // => { top_occupations: [...] }
```

### Source Fields

One common use case with terms aggregations is getting a label. Let's say the `occupation` field is a string, but there's a corresponding `occupation_id`. We probably want to aggregate on the canonical identifier (`occupation_id`) rather than the corresponding label which might change over time. You never know when Wizards might decide to rebrand as Warlocks.

This presents a problem when delivering results to an end-user:

```ts
search.aggs.terms("occupation_id")
search.aggResults // =>
// {
//   occupation_id: [
//     { key: 123, count: 100 },
//     { key: 456, count: 200 },
//     ... etc ...
//   ]
// }
```

We're executing the correct *query*, but there's no human-friendly label to go with these keys. `es-y` solves this with `.sourceFields`:

```ts
search.aggs.terms("occupation_id").sourceFields(["occupation"])
search.aggResults // =>
// {
//   occupation_id: [
//     { key: 123, count: 100, sourceFields: { occupation: "Alchemist" },
//     { key: 456, count: 200, sourceFields: { occupation: "Barkeep" },
//     ... etc ...
//   ]
// }
```

We now get back a friendly label (and/or anything else we'd like). We accomplish this with an under-the-hood [Top Hits Aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/7.3/search-aggregations-metrics-top-hits-aggregation.html), which grabs one of the documents we're aggregating and returns the fields we request.

### ensureQuality

When aggregating it's important to note that [by default these numbers are approximate](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-terms-aggregation.html#search-aggregations-bucket-terms-aggregation-approximate-counts). Though everything looks correct with smaller datasets, numbers can be slightly off when dealing with millions of records.

This is because we're aggregating across shards. Let's say you want the top 10 occupations, and your data is in 3 shards. Elastic queries each shard independently and adds all the numbers together. The problem is that the top 10 might be the same for shards 1 and 2, but shard 3 has slightly different data that causes the #10 result to slip to #11, meaning when we add everything together we're no longer comparing apples to apples.

`es-y` has a trick up its sleeve for this scenario. We'll execute 2 requests - first querying the top *thirty*, grabbing those identifiers, then requesting an aggregation with those identifiers in a filter. This ensures everything is apples to apples, at the cost of performance.

Because executing 2 requests is slower and your dataset might not need it, this behavior is opt-in with `ensureQuality`:

```ts
search.aggs.terms("occupation", { size: 10 }).ensureQuality()
```

Everything else works as normal, but 2 requests will fire under the hood.

Date Histograms
===============

[Date histograms](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-datehistogram-aggregation.html) group values by a time interval. Let's say we want to see the total number of people born per year:

```ts
const search = new ThronesSearch()
search.aggs.dateHistogram("createdAt", { interval: "year" }) // created_at would also work
await search.execute()
search.aggResults // =>
// {
//   createdAt: [
//     {
//       key: "2019-01-01T00:00:00.000Z"
//       count: 100
//     },
//     {
//       key: "2020-01-01T00:00:00.000Z",
//       count: 200
//     },
//     ... etc ...
//   ]
// }
```

Feel free to format the date in the response:

```ts
search.aggs.dateHistogram("createdAt", { interval: "year", format: "yyyy-MM-dd" })
```

Or use the `minDocCount` option to ensure only date intervals with at least N results come back:

```ts
search.aggs.dateHistogram("createdAt", { interval: "year", minDocCount: 1 })
```

Ranges
=======


Nested Child Aggregations
===================