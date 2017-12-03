This is an introduction into the document store; MongoDB. The main topic is designing a MongoDB database. The topic is split up into two parts:

- Scheme Design
- Indexes

## Scheme Design
When it comes to scheme design, you will have a few things you can do when designing a [MongoDB](https://www.mongodb.com/). The following sections will contain examples from the MongoDB website.

### Relations
---
#### One-to-One
Consider that there are two collections, E.g. person and address. This would be the way to do it in a relational database. In MongoDB the user can embed data into other documents (see example 2).


Example 1:
```
{
   _id: "joe",
   name: "Joe Bookreader"
}

{
   patron_id: "joe",
   street: "123 Fake Street",
   city: "Faketon",
   state: "MA",
   zip: "12345"
}
```

Example 2:
```
{
   _id: "joe",
   name: "Joe Bookreader",
   address: {
              street: "123 Fake Street",
              city: "Faketon",
              state: "MA",
              zip: "12345"
            }
}
```

#### Embedded One-to-Many
For this relation the same applies as above. But the difference here is that a person can have multiple addresses. This translates into example 3 when the database is relational.

Example 3:
```
{
   _id: "joe",
   name: "Joe Bookreader"
}

{
   patron_id: "joe",
   street: "123 Fake Street",
   city: "Faketon",
   state: "MA",
   zip: "12345"
}

{
   patron_id: "joe",
   street: "1 Some Other Street",
   city: "Boston",
   state: "MA",
   zip: "12345"
}
```
This design can be optimized for MongoDB, this will improve the read and write speed of our database. To solve this issue the data can be embedded into the the person document. By not having to go into multiple collection the read and write operation is simplified and a lot faster.

```
{
   _id: "joe",
   name: "Joe Bookreader",
   addresses: [
                {
                  street: "123 Fake Street",
                  city: "Faketon",
                  state: "MA",
                  zip: "12345"
                },
                {
                  street: "1 Some Other Street",
                  city: "Boston",
                  state: "MA",
                  zip: "12345"
                }
              ]
 }
```
#### Referenced One-to-Many
There are two ways of portraying a one to many relationship in MongoDB. 

1. Put everything into one collection
2. Split it up into two collections. (relational way)

For this example the following types are used: publisher and a book.

This example uses an embedded document to portrait the one to many relationship. The downside to this is update speed. When the publisher changes every document needs to be updated. Use this method only when the data used is rarely updated.

```
{
   title: "MongoDB: The Definitive Guide",
   author: [ "Kristina Chodorow", "Mike Dirolf" ],
   published_date: ISODate("2010-09-24"),
   pages: 216,
   language: "English",
   publisher: {
              name: "O'Reilly Media",
              founded: 1980,
              location: "CA"
            }
}

{
   title: "50 Tips and Tricks for MongoDB Developer",
   author: "Kristina Chodorow",
   published_date: ISODate("2011-05-06"),
   pages: 68,
   language: "English",
   publisher: {
              name: "O'Reilly Media",
              founded: 1980,
              location: "CA"
            }
}
```

The following example uses two collections a publisher and a book. A publisher has many books, the way it is utilized here is by aggregating ObjectId's into an array. The downside to this is that it is an array without any bounds.

```
{
   name: "O'Reilly Media",
   founded: 1980,
   location: "CA",
   books: [123456789, 234567890, ...]
}

{
    _id: 123456789,
    title: "MongoDB: The Definitive Guide",
    author: [ "Kristina Chodorow", "Mike Dirolf" ],
    published_date: ISODate("2010-09-24"),
    pages: 216,
    language: "English"
}

{
   _id: 234567890,
   title: "50 Tips and Tricks for MongoDB Developer",
   author: "Kristina Chodorow",
   published_date: ISODate("2011-05-06"),
   pages: 68,
   language: "English"
}
```

The best solution for this problem would be referencing the publisher in the book by just the ObjectId. There will be some loss in read speed, but it will improve the write speed.

```
{
   _id: "oreilly",
   name: "O'Reilly Media",
   founded: 1980,
   location: "CA"
}

{
   _id: 123456789,
   title: "MongoDB: The Definitive Guide",
   author: [ "Kristina Chodorow", "Mike Dirolf" ],
   published_date: ISODate("2010-09-24"),
   pages: 216,
   language: "English",
   publisher_id: "oreilly"
}

{
   _id: 234567890,
   title: "50 Tips and Tricks for MongoDB Developer",
   author: "Kristina Chodorow",
   published_date: ISODate("2011-05-06"),
   pages: 68,
   language: "English",
   publisher_id: "oreilly"
}
```

### Scheme Decisions
---
To make the best decision in designing a scheme in MongoDB, [William Zola, Lead Technical Support Engineer at MongoDB](https://www.mongodb.com/blog/post/6-rules-of-thumb-for-mongodb-schema-design-part-3) has a few rules of thumb.

1. Favor embedding unless there is a compelling reason not to
2. Needing to access an object on its own is a compelling reason not to embed it
3. Arrays should not grow without bound. If there are more than a couple of hundred documents on the “many” side, don’t embed them; if there are more than a few thousand documents on the “many” side, don’t use an array of ObjectID references. High-cardinality arrays are a compelling reason not to embed.
4. Don’t be afraid of application-level joins: if you index correctly and use the projection specifier (query that only returns the field specified and not the whole document) then application-level joins are barely more expensive than server-side joins in a relational database.
5. Consider the write/read ratio when denormalizing. A field that will mostly be read and only seldom updated is a good candidate for denormalization: if you denormalize a field that is updated frequently then the extra work of finding and updating all the instances is likely to overwhelm the savings that you get from denormalizing.
6. As always with MongoDB, how you model your data depends – entirely – on your particular application’s data access patterns. You want to structure your data to match the ways that your application queries and updates it.

The main choices are as followed:

- For “one-to-few”, you can use an array of embedded documents
- For “one-to-many”, or on occasions when the “N” side must stand alone, you should use an array of references. You can also use a “parent-reference” on the “N” side if it optimizes your data access pattern.
- For “one-to-squillions”, you should use a “parent-reference” in the document storing the “N” side.

Once you’ve decided on the overall structure of the data, then you can, if you choose, denormalize data across multiple documents, by either denormalizing data from the “One” side into the “N” side, or from the “N” side into the “One” side. You’d do this only for fields that are frequently read, get read much more often than they get updated, and where you don’t require strong consistency, since updating a denormalized value is slower, more expensive, and is not atomic.

## Indexes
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