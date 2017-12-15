## Component lifecycle management

The reloaded workflow was described first here [reloaded workflow][1].

[1]:  http://thinkrelevance.com/blog/2013/06/04/clojure-workflow-reloaded

The reloaded workflow uses **components** that can be started or stopped, arranged together into a **system**. During development, the system is started in a running REPL. After source files are changed, the system is stopped, the source files reloaded, and the system started once more.
This can be put into a single command or even attached to a shortcut.

A component could include stuff like

* reading configuration
* database connection
* running a Jetty server

A short list of libraries offering support for this approach:

* https://github.com/stuartsierra/component
* https://github.com/weavejester/integrant
* https://github.com/tolitius/mount