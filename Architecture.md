
Backend: event log - Apache Pulsar
Middleware: Stream processing like Apache Kafka's streams, maybe Apache Samza?
Frontend API: GraphQL?

https://gist.github.com/OlegIlyenko/a5a9ab1b000ba0b5b1ad

https://github.com/sangria-graphql/sangria-subscriptions-example

**How do you perform time-based queries? **
**What types of queries are there?**
1) "what is the current state of my database?" - GraphQL
   or, "what is the current answer to this query?" - GraphQL
2) "what was the state of my database at point X?" - GraphQL
   or, "what was the answer to this query at point X?" - GraphQL
   however this requires knowing the state of all affected objects at point X, which means
   calculating a projection for all of those affected objects at point X.
3) "how has this particular object changed over time?" - event stream
4) "how did this particular field, in this particular object, change over time?"
5) "how did this particular field, in all objects, change over time?"
6) "how many new objects did we get over time?"
7) "how many objects were in X particular group over time?" (easy, just model a Group and montior changes to the Group object over time)
8) "how did this particular field change over time, in relation to these other fields?"

## How do you perform historical queries with an evolving schema? How do you address schema changes? Do you manipulate past events to conform to a new schema, or do you force the current application to handle all types of past events?

_Data is **time bound** but schemas are only present_

### For "Add/delete object" or "Add/delete field" schema changes, it's easy
Model an Object over time. If the object doesn't yet exist, then it doesn't exist. When it's created, it's available. If it's archived, it also doesn't exist again. Likewise, if a field doesn't exist - then it doesn't exist. When we first start capturing data in that field, it begins existing. If we stop capturing data, then it still exists. If we archive the data, then it doesn't exist any more -- unless we want to un-archive it. 

It doesn't matter if the data is archived -- the schema still needs to exist. 

### For "Rename object" or "Rename field" schema changes, modify the event stream

### For "split object", modify the event stream
An "object" maps to a "topic", so we would need to decide which events are relevant to which object -- and duplicate events if they are relevant to both objects -- then split them out into different streams. 

### For "merge object", modify the event stream
Simply rename field names if they conflict, then merge the event streams, then update the projections to work on the single combined object. 