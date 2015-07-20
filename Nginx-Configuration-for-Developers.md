The CherryPy server used for SuttaCentral is perfectly capable of serving all content required for the website.

For performance and security reasons, we normally run it behind Nginx in a production environment. It is very easy to set this up for a development environment, doing so will give a slight performance improvement, as Nginx is much more efficient at delivering lots of small files, as is the case in the development envinroment with the many small individual javascript files.

First install Nginx, the package manager version is fine:
```
sudo apt-get install nginx
```

The nginx configuration lives in `/etc/nginx`, to add a site, create a file in `/etc/nginx/sites-available`

For example, create a file `/etc/nginx/sites-available/sc-local`, containing the following:
```nginx
server {
  listen 80;
  server_name localhost;
  access_log /var/log/nginx/sc-local.log;
  error_log /var/log/nginx/sc-local.log error;
  
  # This should point to your suttacentral static folder
  root /home/USER/suttacentral/static;

  # serve static files
  location ~ ^/(css/|files/|fonts/|img/|js/|404.html|apple-touch-icon.*\.png|favicon\.ico$|humans\.txt$|maintenance\.html|robots\.txt$) {
    expires max;
  }  

  location / {
    proxy_set_header Host $host;
    proxy_pass http://localhost:8800;
  }

  error_page 502 /maintenance.html;
}
```

Update the `root` parameter. Note that Nginx is very finicky about semicolons, a line should always end in a semi-colon.
Also in the above setup, for static files `expires` is set to `max`, this will result in your browser caching static files. This isn't always a desirable thing for development, but your browser will still request fresh copies whenever you refresh/reload the page. You can set expires to 0 to disable caching.

By default, Nginx reads config files from `/etc/nginx/sites-enabled`, convention is to create the file in `sites-available` and then symlink it to sites-enabled:
```bash
cd /etc/nginx/sites-enabled
sudo ln -s ../sites-available/sc-local
```

Finally you need to tell nginx to reload config:
```bash
sudo nginx -s reload
```

Now you should be able to point your browser at http://localhost and browse the site through Nginx. Note you can still bypass Nginx by pointing your browser at http://localhost:8800