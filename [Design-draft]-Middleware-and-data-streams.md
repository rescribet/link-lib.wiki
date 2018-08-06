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

### Basic stack
Development only middlewares are denoted with the capital letter d.

|        stack          |         consumes          |      produces           |
|-----------------------|---------------------------|-------------------------|
|        exec()         |           n/a             |   literal or promise    |
|D    action logger     |        all actions        |         n/a             |
|     DataProcessor     |    ll:network/* actions   |  ll:store/* actions     |
|       RDFStore        |     ll:store/* actions    |    ll:dataUpdate        |
|    ontola actions     |     ontola:* actions      |         ?               |


### Functional considerations

#### Stacking

Should each middleware call the next like in redux/express/koa, or should the stack be predetermined?

When using a (classical) next-call based approach, each middleware is responsible for calling the `next` function. In redux, the middleware is expected to pass the current value. Opposite from koa, where each middleware seems to have pre-bound arguments to ensure consistency (arguably against a small run-time cost) in which state changes are mediated via a context object. The redux model allows any middleware to propagate ad-hoc events.

When using a predetermined stack with observable streams, the pipes have to be set up ahead of time and therefore _must_ define their switching logic in a declarative manner, possibly resulting in more readable/predictable and performant behaviour.

#### Shared state

Each middleware is able to transform incoming actions, create side-effects (I/O), and create new (ad-hoc) actions. Roughly three function types exist (AFAIK, I'm no mathematician), _pure functions_ which use their arguments to produce a result, _methods_ which consume a domain to produce their result (or modify the domain directly), and combinations of those two. So the primary methods for passing state into a function would either be having arguments or access to the domain.

So on one extreme there is domain-only state; all the arguments possibly including the function name have to be prepared in the store before execution by creating an execution context object. And on the other hand, passing all arguments as literal arguments to the middleware.

Since simplicity, consistency and predictability are desirable features when in comes to application reasoning, it makes sense to require the middleware to act as a pure function. This however limits the possibilities for implementing more powerful middlewares, i.e. allowing both reading _and_ writing to the store (the domain).

Acquiring consistent behaviour across time while keeping powerful possibilities, if possible, would therefore require some constraints as to what a middleware may do in order to process an action. It is self-evident that if subsequent middleware layers read and write to the same data as the normal application works on, inconsistent behaviour will arise since middleware operations aren't timed to other read-write operations (like the fetcher).

So if the store is to be used in processing (to enable advanced possibilities) it must be guaranteed that the (functional) result of each layer is a function of either the arguments, or an externally write-protected resource in the store. To acquire isolation in each layer and thus that inter-action execution flow stays consistent across store changes, layers are free to access the store but can't use the data for the purpose of changing execution flow. In other words, all execution path dependent data must fall within the functional context, which means that the code-path of each event will be deterministic, but that resulting changes to the store and I/O are (possibly) not.