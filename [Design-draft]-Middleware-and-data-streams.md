The action execution system is limited to schema:Action objects that result in network requests. Though this allows the system to declaratively describe the hypermedia system through the same mechanism as is the data, it doesn't allow for more dynamic operations on the data store.

The most simple solution is allowing the action handler to be swapped by the end-user, though this would either result in a very capability-limited system or the emergence of one behemoth implementation or just another abstraction library, since the ability to share and complement implementations of different data-transforming modules dramatically increases the usefulness of the system (as proven in numerous libraries such as redux, express/koa, and others).

## Proposed solution: middleware

Maybe `execActionByIRI` just inputs the IRI+args into a pipeline of connected middlewares. Each middleware in turn may transform the input and pass the result to the next middleware.

Possible signature: (lrs: LinkedRenderStore) => (nextPipe: Observable) => value$;

Use cases:
 - Logging data requests
 - Batching data requests
 - Implementing (virtual) resource executors
 - Create side-effects / chain implementation?
 - Replace current middleware with redux-observable epic - So we can push version actions via a uniform interface

Replaced method entrypoints:
 - getEntity
 - execActionByIRI
 - parseResponse?
 - processDelta?

Requires breaking implementation changes:
 - subscribe
 - buffer/broadcast
     To decrease duplicate work caused by propagating many tiny changes rapidly, the current buffer system stores
     all changes until some 'acceptable' level of changes is acquired (flushes are marked manually by calling
     `broadcast`, which will schedule an update or execute immediately depending on the arguments). The current
     `changeBuffer` implementation might be rewritten as as a (top-level) buffered stream propagating data
     changes in the system, with the ability to manually emit a closing notifier.

## Basic stack
Development only middlewares are denoted with the capital letter d.

|        stack          |         consumes          |      produces           |
|-----------------------|---------------------------|-------------------------|
|        exec()         |           n/a             | literal value or pomise |
|D    action logger     |        all actions        |         n/a             |
|     DataProcessor     |    ll:network/* actions   |  ll:store/* actions     |
|       RDFStore        |     ll:store/* actions    |    ll:dataUpdate        |
|    ontola actions     |     ontola:* actions      |         ?               |