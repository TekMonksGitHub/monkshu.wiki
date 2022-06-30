# Installing and configuring a Monkshu app 
To run an application inside Monkshu follow the following steps.

1. The backend and frontend need to be linked to the server's backend and frontend directories. The easiest way to accomplish this is to place both Monkshu and the app in the same root folder and run the script `mklink.[sh|bat] <appname>` to create the symbolic links. On Windows, this command must be run as the administrator.

2. Once the links exist, the server's frontend must be configured to redirect the host URL to the application URL. This can be achieved in various ways. The file default_app.json must be created at the path `<monkshu>/frontend/framework/default_app.json` and configured. 

3. Restart the server after step 3 and navigate to `http://hostname:9090/` and the server should be automatically redirected to the application.

# Configuring `default_app.json`
Unless a default application is configured, the browser will show the following message if navigated to `https://hostname:port/`. To fix this follow one of the following options.

![image](https://user-images.githubusercontent.com/16070987/176371907-12d83345-b962-4ae8-bacc-dcfdf5d65db3.png)

The default app can be configured in multiple ways by following these steps for configuring `<monkshu>/frontend/framework/default_app.json`.

### Option 1
As below, this will then route to `http(s)://<hostname>:port/apps/appname/index.html`
```
"appname"
```

### Option 2
As below, this will then route to the given URL without any further interpretation
```
http(s)://<hostname>:port/apps/appname/my_custom_landing_page.html
```

### Option 3
As below, this will then route on a virtual host basis to the given app
```
{
    "test1.monkshu.org:8080":"http://test1.monkshu.org:8080/apps/test1/index.html",
    "test2.monkshu.org:8080":"http://test2.monkshu.org:8080/apps/test2/index.html"
}
```

### Option 4
As below, this will then route on a virtual host basis to the given app, possibly changing hosts
```
{
    "test1.monkshu.org:8080":"http://localhost.monkshu.org:8080/apps/test1/index.html",
    "test2.monkshu.org:8080":"http://localhost.monkshu.org:8080/apps/test2/index.html"
}
```

### Option 5
Alternatively instead of `default_app.json` configure the file to `<your_app>/frontend/apps/<your_app>/conf/httpd.json` to manage routing, using the `redirect` extension. This option allows the server to reroute to your app, without having to modify any files under the Monkshu filesystem tree. So it may be a better option to use for automated deployments.

A sample configuration is shown below which, in addition to routing, also sets up an SSL-enabled website with disk caching turned on.

```
{
    "extensions": ["redirect", "diskcache"],
    "redirects": [{"^http(.*)://([^/]+?)/index.html$":"http{{{$1}}}://{{{$2}}}/apps/<myappname>/index.html"},
        {"^http(.*)://([^/]+?)/$":"http{{{$1}}}://{{{$2}}}/apps/<myappname>/index.html"},
        {"^http(.*)://([^/]+?)$":"http{{{$1}}}://{{{$2}}}/apps/<myappname>/index.html"}],
    "diskCache": {"refresh": 1000, "dontCache": [".*\\.pdf"], "maxSizeInMB": "1024", "ignoreAfterMaxHits":10},
    "httpdHeaders": {"Cache-Control": "no-cache"},
    "ssl": true,
    "sslKeyFile":"<path to the SSL certs>/etc/dnsip_privkey.pem",
    "sslCertFile":"<path to the SSL certs>/etc/dnsip_fullchain.pem",
    "enableGZIPEncoding": true,
    "port": 443
}
```

All of these are redirects and the browser's URL will change. 

Alternatively one can also use the proxy extension in `<your_app>/frontend/apps/<your_app>/conf/httpd.json` to manage routing without changing URLs (transparent routing). See the file `<monkshu>/frontend/server/conf/httpd.readme` for instructions on how to setup transparent routing, if your application needs it.