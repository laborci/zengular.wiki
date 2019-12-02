A zengular-router egy példányosított Router-t exportál, amint ezt a csomagot beemeled az alkalmazásodba, azonnal ráül a böngésző `popstate` listenerre, azaz figyeli az url változásokat.

# router singleton

## go(path)

A `go` metódussal tudsz új url-re váltani. Az útvonalnak mindenképpen `/` jellel kell kezdődnie. Ha ezt nem írtad bele, akkor azt automatikusan kiegészíti.

## listen(pattern, handler)

Létrehoz egy új `Route` objektumot, a megadott paraméterek alapján. A handler meg fogja kapni az adott route-hoz tartozó argumentumokat és a teljes útvonalat is.

## errorHandler(handler)

Amennyiben nem talál a `router` az aktuális url-nek megfelelő route-ot, akkor az hibakezelő metódust hívja meg, amit az `errorHander` metódustban tudsz átadni a router-nek. A hibakezelő metódust argumentumként megkapja az aktuális url-t.

## addClickEventListener()

A body-ra fűz egy kettintás eseménykezelőt, ami akkor fut le, ha olyan elemen érzékel kattintást, aminek van `dataset-go-to-route` attributuma, és az ebben az attributumban megadott url-el meghívja a `go` metódust.

## setup(routes)

Ha nem egyesével szeretnéd felépíteni a routingot a `listen` metódus hívogatásával, hanem egy objektumba szervezed a route-okat, akkor azt az objektumot átadva a setupnak, egy hívással felparaméterezheted a router-t.

```js
router.setup({
  "index": new Route("/", args => {...} ),
  "articles": new Route("/articles", args => {...} ),
  "article": new Route("/article/{id}", args => {...} )
});
```

# Route

A router `Route` objektumokkal dolgozik.

## constructor(pattern, handler= null)

A kötelező argumentum csak a pattern, a handler-t később is hozzáadhatod a Route-hoz. A pattern nem reguláris kifejezés, hanem glob pattern illesztéssel működik. Nevesített rgumentumot, argumentumokat is definiálhatsz benne `{arg}` szintaxist használva: `/article/{id}`.

## setHandler(handler)

A route kezelője. A handler megkapja az argumentumokat és a teljes url-t is paraméterként.

## as(name)

névvel láthatod el a route-odat, így később könnyen hivatkozhatsz rá.

```js
router.listen('/article/{id}', args => {...} ).as('article');
console.log(router.routes['article']);
```
## go(args)

Az adott route-hoz legenerálja az url-t - felhasználva az args objektumban kapott értékeket - és elnavigál az adott oldalra.

# Best practice

## Route-ok definiálása egy külön fáljban, handler-ek nékül:

```js
import {Route} from "zengular-router";

let routes = {
  "index": new Route("/"),
  "articles": new Route("/articles"),
  "article": new Route("/article/{id}")
}

// vagy amennyiben csak a fentieknek példának
// megfelelően csak a patternekkel hozod létre
// a route-okat, akkor nem kell példányosítanod,
// azt a rendszer később megteszi neked így a
// route-jaidat megadhatod a következőképpen is:

let routes = {
  "index": "/",
  "articles": "/articles",
  "article": "/article/{id}"
}

export default routes;
```

## Handlerek hozzáadása

tipikusan a gyökér applikációban.

```js
import {router} from "zengular-router";
import {routes} from "./routes";

router.setup(routes);

// A route-ok nevét az IDE ismerni fogja!
routes.index.setHandler( args => {...} );
routes.articles.setHandler( args => {...} );
routes.article.setHandler( args => {...} );
```

## Navigálás egy route-ra

```js
import {routes} from "./routes";

routes.article.go({id: articleId});
```