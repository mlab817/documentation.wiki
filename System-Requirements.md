# 6.1 Server

The server hosting the application was provided by the Information and Communications Technology Service with the following details:

| Config Variable    | Value            |
|--------------------|------------------|
| Server Name        | DA-PIPS          |
| Operating System   | CentOS 7         |
| IP Address (Local) | 172.16.200.63    |
| Username:          | pips-user        |
| Password:          | 3vG$79wHNWvGh2ma |
| Public IP Address  | 115.146.161.188  |

The applications are hosted at DA on-premise powered by a CentOS 7 operating system with 4GB RAM and 100GB storage.

| Application    | URL                           | Tools Used                        |
|----------------|-------------------------------|-----------------------------------|
| Backend        | https://api.pips.da.gov.ph    | Laravel + combination of packages |
| Frontend       | https://pips.da.gov.ph        | React                             |
| Manual         | https://manual.pips.da.gov.ph | Docusaurus                        |
| Database       |                               | MySQL                             |
| Email Provider |                               | Gmail                             |
| Web server     |                               | Apache                            |
| Queueing       |                               | Supervisor                        |

The following services have been installed on the server:

1. [httpd](https://httpd.apache.org/) - The Apache HTTP Server is a free and open-source cross-platform web server software, released under the 
   terms of Apache License 2.0. Apache is developed and maintained by an open community of developers under the auspices of the Apache Software Foundation.
2. [postgresql](https://www.postgresql.org) - PostgreSQL, also known as Postgres, is a free and open-source relational database management system 
   emphasizing extensibility and SQL compliance. It was originally named POSTGRES, referring to its origins as a successor to the Ingres database developed at the University of California, Berkeley.
3. [supervisord](http://supervisord.org/) - Supervisor is a client/server system that allows its users to monitor and control a number of 
   processes on UNIX-like operating systems.
4. [Composer](https://getcomposer.org/) - Composer is a tool for dependency management in PHP. It allows you to declare the libraries your project depends on and it will manage (install/update) them for you.

# 6.2 Software Dependencies

For the backend, we also used the following packages to extend the functionalities of the application:

- **Laravel Excel (maatwebsite/excel)** - exporting project information to Excel file;
- **Laravel DomPDF (barryvdh/laravel-dompdf)** - exporting project profile to PDF;
- **Simple QrCode (SimpleSoftwareIO/simple-qrcode)** - generating QR code for project profile link;
- **JWT Auth (PHP-Open-Source-Saver/jwt-auth)** - generating JWT tokens for authenticating users in the REST API;
- **Nanoid-PHP (hidehalo/nanoid-php)** - generating short uuid for projects; and
- **TeamTNT Search Driver (teamtnt/laravel-scout-tntsearch-driver)** - add full-text search capabilities to the system.

For the frontend, we also used the following packages to extend the functionalities of React:

- **AntDesign** - ready-made components of user interface as well as charts.
- **Axios** - handle interaction with the Laravel application;
- **Copy to Clipboard** - copying data to clipboard; and
- **Moment** - handle manipulation of dates.

For the development environment, the following pieces of software were installed:

- Composer for managing dependencies of Laravel;
- Laravel Valet for local web server;
- MySQL server for database and DBeaver Community Edition for graphical user interface for database management; and
- Node and NPM for frontend development.

[Github](https://github.com) was used as the version control system with the following repositories:

| Application                                         | URL                                          |
|-----------------------------------------------------|----------------------------------------------|
| Backend                                             | https://github.com/mlab817/pipsv2.git        |   
| Frontend                                            | https://github.com/mlab817/pips-react.git    | 
| Manual                                              | https://github.com/mlab817/pips-docs.git     |

# 6.3 Recommended Competencies

1. Laravel Developer (experience working in REST API development is a plus).
2. React Developer with familiarity in responsive design (experience in using Ant Design is a plus).
3. Database management particularly PostgresQL.
4. Server management particularly CentOS 7.
5. Familiarity with investment programming is a plus.