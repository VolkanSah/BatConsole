# Why Apache?

Apache is a mature web server and a good fit for the PHP development environment in this project. Nginx is equally capable as a web server and reverse proxy. Neither is automatically faster for every dynamic application. Results depend on the application, PHP configuration, concurrency, hardware and workload.

## Where Apache fits well

* **Per directory configuration with `.htaccess`.** Changes apply without a restart and without root access. Practical for CMS platforms and several projects on one box.

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php?route=$1 [QSA,L]
```

* **PHP integration.** The Apache module runs PHP inside the server process, PHP-FPM runs it as a separate service. Choose one deliberately, see [Chapter 2](cap-2.md#2-apache-and-php).
* **Modules.** `mod_rewrite`, `mod_ssl`, `mod_deflate`, `mod_headers`, `mod_proxy_balancer`. Third party modules such as `mod_security` and `mod_evasive` exist but need tuning.
* **Virtual hosts** for several local projects.
* **Status page** for basic diagnostics, restrict it to localhost:

```apache
<Location "/server-status">
    SetHandler server-status
    Require local
</Location>
```

`UserDir` serves apps from user home directories, but it does not isolate untrusted users on its own.

## Which server for what

| Scenario | Fits better |
|----------|-------------|
| Static files | Nginx |
| Reverse proxy in front of an app server | Nginx |
| REST APIs and microservices | Nginx |
| CMS platforms (WordPress, Joomla) | Apache |
| PHP frameworks with per directory rules | Apache |
| Shared or multi user setups | Apache |

Nginx open source supports several load balancing methods, not only round robin. Some features (advanced monitoring, active health checks) are part of the commercial Nginx Plus.

## Measure, do not guess

If performance matters, benchmark your own application with the same PHP version and settings on the BatConsole:

```bash
sudo apt install apache2-utils
ab -n 1000 -c 20 http://127.0.0.1/
```

Write down hardware, versions and settings with every result. A 2010 laptop and a modern server rank things differently.

[Back to README](README.md) | [Why Ubuntu](why-ubuntu.md)
