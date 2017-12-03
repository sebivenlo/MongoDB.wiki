In MongoDB indexes are used to greatly improve the speed of querying the database. Indexes are special data structures they use the B-tree data structure. [B-tree](https://en.wikipedia.org/wiki/B-tree) is a self-balancing tree data structure that keeps data sorted and allows searches, sequential access, insertions, and deletions in logarithmic time. There are different types of indexes in and each have their own use case.

- Single Field Indexes
- Compound Indexes
- Multikey Indexes
- Text Indexes
- 2dsphere Indexes
- 2d Indexes
- geoHaystack Indexes
- Hashed Indexes

Each index can have properties, for example, forcing a field to be unique. This will ensure that only one document is in the collection with that value.

THe most important application of an index is to speed up your queries. Let's take a look at an example. Given that there are 10 documents in the collection. For this example we'll use the field "height" and execute the following query:

```bash
> db.inventory.find(
   { height: { $gte: 150, $lte: 185 } })
   .explain("executionStats")
```

This query will return 3 documents that meet the condition. The field is not yet indexed and .explain() will return:

```bash
{
   "queryPlanner" : {
         "plannerVersion" : 1,
         ...
         "winningPlan" : {
            "stage" : "COLLSCAN",
            ...
         }
   },
   "executionStats" : {
      "executionSuccess" : true,
      "nReturned" : 3,
      "executionTimeMillis" : 0,
      "totalKeysExamined" : 0,
      "totalDocsExamined" : 10,
      "executionStages" : {
         "stage" : "COLLSCAN",
         ...
      },
      ...
   },
   ...
}
```

By looking at totalDocsExamined you can see that it examined the whole collection. This is not efficient if the collection has millions of documents. Let's make an index of the field "Height" and execute the query again.

```bash
> db.inventory.createIndex( { quantity: 1 } )
```

```bash
> db.inventory.find(
   { height: { $gte: 150, $lte: 185 } })
   .explain("executionStats")
```

```
{
   "queryPlanner" : {
         "plannerVersion" : 1,
         ...
         "winningPlan" : {
               "stage" : "FETCH",
               "inputStage" : {
                  "stage" : "IXSCAN",
                  "keyPattern" : {
                     "quantity" : 1
                  },
                  ...
               }
         },
         "rejectedPlans" : [ ]
   },
   "executionStats" : {
         "executionSuccess" : true,
         "nReturned" : 3,
         "executionTimeMillis" : 0,
         "totalKeysExamined" : 3,
         "totalDocsExamined" : 3,
         "executionStages" : {
            ...
         },
         ...
   },
   ...
}
```

When looking at the totalDocsExamined we see that it only examined 3 documents instead of the whole collection. By only creating the index we greatly improved our query performance. Therefore design the indexes based on the queries the application will run on your MongoDB.