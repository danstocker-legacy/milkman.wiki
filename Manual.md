Milkman Manual
==============

Routing is the prime mover of the application.

It is the first *routing event* that will kick in the application machinery, building and instantiating the necessary classes on the fly.

As the application route changes, so does the application state. (Reloading the application at a specific route should end up with an identical state as if we navigated there without reload.) Looking at the route gives a general understanding of the current state of the application.

**A route is designed well if it meaningfully reflects the application state.**

Route paths
-----------

Routes may be expressed as paths, ie. in the form of `'path/to/some/state'`. This is different from `sntls.Path`-based paths in its delimiter symbol, but shares most other properties and features. The slash notation is there to make a stronger connection between the `Route` instance and the URL hash in which ultimately the route manifests.

The following example shows the route “videos//0/video/4”. Parts of the route gain their meaning in the context of the page they represent.

![Route](https://dl.dropboxusercontent.com/u/9258903/CodePristine/url-hash.png)

The `Route` as a class, has the `Evented` trait, allowing subscription and triggering of routing events through it.

### Validation

The application is supposed to subclass `Route` to represent domain-specific routes, and delegate a suitable surrogate to it (eg. all `Route`’s that begin with ‘domain/’ should be instances of `DomainRoute`). The primary reason for this is to provide validation, but it’s also important for specific route paths to have their own APIs.

For instance, a domain-specific route for `videos/:video` would look like:

    namespace.VideosRoute = milkman.Route.extend()
        .addMethods({
            init: function (routePath) {
                this.domain = routePath.asArray[0];
                this.videoId = routePath.asArray[1];
            }
        });

With a surrogate, so that each route with a domain "videos" will be of the correct type:

    milkman.Route.addSurrogate(namespace, 'VideosRoute', function (routePath) {
        return routePath.asArray[0] === 'videos';
    });

Finally, to check whether a route is actually a `videos` route:

    // true for routeString = 'videos/1'
    // false for routeString = 'user/3'
    routeString.toRoute().isA(namespace.VideosRoute);

Route validation is used to determine how routes will be processed: will the application re-route to somewhere else, or update its state accordingly.

### Routing events

Whenever the URL hash changes, or the application starts, a routing event is dispatched signifying that a state change is necessary.

Routing events traverse a specific event space dedicated to routing. There are three basic types of routing events:

- `milkman.Router.EVENT_ROUTE_LEAVE`: triggered when the application is leaving a route. At this point, the URL hash has already changed, but there is still a chance to revert the route change by calling .preventDefault() on the captured event.
- `milkman.Router.EVENT_ROUTE_CHANGE`: triggered when a route has been left and the application is ready to move on to the new route.

For all routing event types, the event carries the following information (apart from properties inherited from `evan.Event`):

- `beforeRoute`: the route the application is navigating away from
- `afterRoute`: the route the application is navigating towards

Subscribing to routing events is as simple as:

    'domain/focus'.toRoute()
        .subscribeTo(milkman.Router.EVENT_ROUTE_CHANGE_AUTH, function (event) {
            app.widgets.SomeClass.create()
                .onRouteChange(event);
        });

We’re wrapping the method call into a function to avoid building the class in *interpretation time*. Routing events are almost always applied statically, ie. when the corresponding source file is loaded, and we must be careful not to access classes unnecessarily at that time.

In practice, routing events are used for mainly two purposes:

- coming up with and forwarding to valid routes in case of invalid routes captured
- instantiating and activating pages upon capturing valid routes

### Navigation

The `Router` class provides API (.navigateToRoute()) to control the application route. However, instead of navigating via `Router` it’s more convenient to use the `Route` API for this, which will call the `Router` API for us, but it’s more expressive.

For instance, navigating to the route shown on the figure above:

    ‘videos//0/video/4’.toRoute()
        .navigateTo();

There is also a way to do silent navigation, which makes the application behave exactly the same as normal navigation, but the new route is not reflected in the window location. To do that, instead of calling `.navigateTo()`, one would call `.navigateToSilent()`.