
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

**How do you perform historical queries with an evolving schema? How do you address schema changes? Do you manipulate past events to conform to a new schema, or do you force the current application to handle all types of past events?**