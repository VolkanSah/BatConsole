# Why Apache?

Apache is a mature web server and a useful choice for this project's PHP development environment. Its modules, virtual hosts and optional per directory configuration can be practical. PHP can run through the Apache module or PHP FPM; choose and test one configuration rather than enabling both without a reason.

Nginx is also a capable web server and reverse proxy. Its open source edition supports several load balancing methods, not only round robin. Neither server is automatically faster for every dynamic application. Results depend on the application, PHP configuration, concurrency, hardware and workload.

Use Apache here because it fits the intended setup and can be tested on the BatConsole. If performance matters, document a reproducible benchmark for the actual application. Do not assume that UserDir or a web server configuration alone isolates untrusted users.
