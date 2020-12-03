## Adapters

* [http-kit](https://github.com/http-kit/http-kit): Written from scratch for Ring
* [ring-undertow-adapter](https://github.com/luminus-framework/ring-undertow-adapter): Undertow adapter
* [aleph](https://github.com/aleph-io/aleph): Netty adapter
* [ring-httpcore-adapter](https://github.com/mmcgrana/ring-httpcore-adapter): Apache HttpCore adapter
* [ring-simpleweb-adapter](https://github.com/netmelody/ring-simpleweb-adapter): SimpleWeb adapter
* [ring-netty-adapter](https://github.com/datskos/ring-netty-adapter): Netty adapter
* [ring-mongrel2-adapter](https://github.com/mikejs/ring-mongrel2-adapter): Mongrel2 adapter 
* [ring-finagle-adapter](https://github.com/sprsquish/ring-finagle-adapter): Finagle adapter

## Frameworks

* [Compojure](https://github.com/weavejester/compojure/wiki): A concise DSL to generate Ring handler functions
* [Luminus](http://www.luminusweb.net/): A batteries included micro-framework
* [Moustache](https://github.com/cgrand/moustache): A micro DSL to wire Ring handlers and middlewares
* [clocks](https://github.com/boymaas/clocks): Clojure Web DSL build on top of compojure, ring and scripture
* [Noir](http://www.webnoir.org): A micro-framework that allows you to rapidly develop websites in Clojure.  **Deprecated** in favor of [lib-noir](https://github.com/noir-clojure/lib-noir)
* [Octohipster](https://github.com/myfreeweb/octohipster): A REST API framework that supports Hypermedia and Swagger


## Middleware

* [ring-basic-authentication](https://github.com/remvee/ring-basic-authentication): Middleware for enforcing basic auth
* [ring-json-params](https://github.com/mmcgrana/ring-json-params): Middleware for parsing JSON into params
* [ring-gzip-middleware](https://github.com/amalloy/ring-gzip-middleware): Middleware for gzip'ing response bodies
* [ring-etag-middleware](https://github.com/mikejs/ring-etag-middleware): Middleware for handling etag'ing and sending appropriate 304 responses
* [ring-upload-progress](https://github.com/joodie/ring-upload-progress): Middleware for parsing multipart uploads and proving progress feedback
* [hoptoad](https://github.com/alandipert/hoptoad): Middleware for sending exceptions to Hoptoad
* [clj-hoptoad](https://github.com/leadtune/clj-hoptoad): Another library for sending exceptions to Hoptoad
* [permacookie](https://github.com/cvillecsteele/permacookie): Set a permanent cookie in users' browsers to identify visitors
* [ring-persistent-cookies](https://github.com/joodie/ring-persistent-cookies): Set persistent cookies with specified expiration date.
* [session-expiry](https://github.com/hozumi/session-expiry): Middleware for setting session timeout
* [ring-partial-content](https://github.com/remvee/ring-partial-content): Middleware for handling partial content requests
* [ring-middleware-format](https://github.com/ngrunwald/ring-middleware-format): Middleware for parsing parameters and emitting responses in JSON or other formats
* [ring-ostrich](https://github.com/sprsquish/ring-ostrich): Expose Ostrich stats
* [dieter](https://github.com/edgecase/dieter): Asset pipeline middleware, inspired by Ruby Sprockets
* [ring-request-headers](https://github.com/rapala/ring-request-headers-middleware): Parse request headers
* [ring.middleware.logger](https://github.com/pjlegato/ring.middleware.logger): Log all requests that go through Ring
* [ring-ratelimit](https://github.com/myfreeweb/ring-ratelimit): Rate limiting
* [ring-rewrite](https://github.com/ebaxt/ring-rewrite): Define and apply rewrite rules
* [lib-noir](https://github.com/noir-clojure/lib-noir): A set of utilities and helpers for building ring apps
* [ring-logger](https://github.com/nberger/ring-logger): Log ring requests and responses, using tools.loggging, timbre, or just anything.
* [ring-range-middleware](https://github.com/patosai/ring-range-middleware): Handles HTTP Range requests

## Session Stores

* [mongodb-session](https://github.com/hozumi/mongodb-session): Http sessions into mongodb
* [ring-session-riak](https://github.com/ossareh/ring-session-riak): Http sessions stored in riak
* [rrss](https://github.com/paraseba/rrss): Redis session store
* [ring-session-memcached](https://github.com/killme2008/ring-session-memcached): Http sessions stored in memcached
* [enduro-session](https://github.com/simlun/enduro-session): A durable Ring session store based on [enduro](https://github.com/alandipert/enduro)'s file-atom
* [jdbc-ring-session](https://github.com/yogthos/jdbc-ring-session): A JDBC backed Ring session store

## Leiningen Plugins

* [lein-ring](https://github.com/weavejester/lein-ring): Leiningen plugin for Ring

## Testing

* [ring-mock](https://github.com/ring-clojure/ring-mock): Generate mock request maps for testing Ring applications

## Utilities

* [Sandbar](https://github.com/brentonashworth/sandbar/wiki): Higher level abstractions for Compojure and Ring
* [graft](https://github.com/hiredman/graft): Translate URIs to functions for Ring
* [Clout](https://github.com/weavejester/clout): HTTP route matching for Ring request maps
* [ring-serve](https://github.com/weavejester/ring-serve): Library for running a development web server in the REPL
* [ring-java-servlet](https://github.com/laurentpetit/ring-java-servlet): Generic servlet for using ring without AOT (only declare servlets in web.xml)
* [necessary-evil](https://github.com/brehaut/necessary-evil): A library for XML-RPC servers and client requests.
* [atompub](https://github.com/mattdw/atompub): A library for Atom syndication (feeds) and the Atom Publishing Protocol for weblog editing and similar.
* [ring.velocity](https://github.com/killme2008/ring.velocity): A Clojure library designed to render velocity templates for ring in clojure.