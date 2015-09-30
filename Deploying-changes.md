The SuttaCentral server is CherryPy running under Python3. `invoke` scripts are used for managing the server. In order for this invoke scripts to function, you need to have SSH credentials for logging into the server.

As python is a scripting language, it is seldom necessary to actually restart the server. Two sets of invoke tasks are provided:

##Quick

`invoke deploy.staging.quick`

`invoke deploy.production.quick`

This is what happens when you run `invoke deploy.*.quick`:

First of all, the server performs a `git pull` in the `suttacentral` and `suttacentral/data` folders, the server is then sent a message over HTTP asking it to reload resources. 

* It will reload Python modules, if they have changed. This is only true of sc.* python modules - it will not reload packages installed via pip. Generally sc.* modules are reload friendly, but this is not guaranteed. For substantial changes to python, it would be wiser to perform a restart. It is unwise to push untested changes to python files, if a module has syntax errors reloading will fail and no harm will be done, more seriously problematic is if the module reloads successfully, but the code raises errors.
* It will recompile css and js assets and immediately start serving the newly compiled assets. If there are scss syntax errors, it will continue to use the old assets.
* It will scan the data (tables, texts), and rebuild the [[TIM]] and [[IMM]], if there are errors in the data causing rebuilding to fail, it will continue to use the old TIM/IMM.
* It will trigger rebuilding of the search indexes (this happens in a background thread).

A `quick` deploy is zero downtime, the server never stops responding to requests, and it simply starts using the new resources as they become available. It is fairly robust in the face of corrupt pushes.

##Full
`invoke deploy.staging.full`

`invoke deploy.production.full`

This is what happens when you run `invoke deploy.*.full`

First of all, the server performs `git pull` in the suttacentral and suttacentral/data folders. It then performs a series of actions such as compiling assets. Once everything is ready to make live, it first creates a test server, which renders a few pages, if the test pages render successfully, it kills the test server and then restarts the actual server.

This will typically cause a few seconds of downtime.

## Things which must be done manually.

Not everything has associated invoke tasks. A few things must be done manually.

### Nginx Config
CherryPy runs behind Nginx. You can edit the Nginx config files under `/etc/nginx/sites-available`, you can then reload with `nginx -s reload`, if the configuration files have syntax errors, Nginx will *refuse to load them* and continue using its existing config, otherwise the changes will be immediately live. Reloading Nginx config is a zero downtime action.