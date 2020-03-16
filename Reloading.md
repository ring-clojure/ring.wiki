Reloading namespaces when a source file is edited can be useful for development. The [ring-devel](https://github.com/ring-clojure/ring/tree/master/ring-devel) library provides middleware for this purpose.

```clojure
(ns myapp
  (:require
   [compojure.core :refer [GET defroutes]]
   [ring.middleware.reload :refer [wrap-reload]]))

(defroutes app
  (GET "/" [] "hello world"))

(def reloadable-app
  (wrap-reload #'app))
```

[Next Page - Interactive Development](https://github.com/ring-clojure/ring/wiki/Interactive-Development)