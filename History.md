## 0.4.0

**(Potentially) breaking change**

Treats both path and hash parts of the URL as parts of the route. Eg. the relative URL `/foo/bar#baz` would translate to the route `foo/bar/baz` just as the URLs `/foo/bar/baz`, or `/#foo/bar/baz` would. This makes pushstate and hash-based routes interchangeable.

Subsequent navigation events will use *either* pushstate *or* hash, as specified by `milkman.usePushState`. Eg. landing on the route `/#foo/bar`, and navigating to the route `baz/qux` would change the URL to `/baz/qux`. 

## 0.3.0

Breaking changes:

- Changes return type of debounced navigation from chainable to (Q) promise.
 - Migration: check if the return value of `Router.navigateToRouteDebounced()` or `Route.navigateToDebounced()` is used anywhere. 
- Upgrades `sntls` to version `0.20.0`.

## 0.2.13

- Adds async and debounced navigation. Adds:
 - `Router.navigateToRouteAsync()`
 - `Router.navigateToRouteDebounced()`
 - `Route.navigateToAsync()`
 - `Route.navigateToDebounced()`
- Various improvements and fixes.

## 0.2.11 - 0.2.12

Upgrades evan to 0.7.

## 0.2.10

Various fixes and improvements.

## 0.2.9

Completes documentation for all classes.

## 0.2.8

Updates dependencies. Functionally equivalent to 0.2.7.

## 0.2.7

- Adds `SilentProxy` for routing under node.
- Various fixes.
