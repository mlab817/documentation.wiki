The following are the steps needed to deploy the application in a CentOS server.

1. Install Apache:

```bash
sudo yum install httpd
```

To set up, follow the instructions provided here: https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7

Make sure you set up Virtual Hosts for the application.

> Note: You need to request the DA-ICTS to enable the domain names in the server; otherwise, the URL will throw
> DNS Server not found.

Following is an example of working VirtualHost configuration:

```apacheconf
<VirtualHost *:80>
ServerAdmin webmaster@pips.da.gov.ph
ServerName pips.da.gov.ph
ServerAlias pips.da.gov.ph www.pips.da.gov.ph

    DocumentRoot /var/www/pips.da.gov.ph/dist
    <Directory /var/www/pips.da.gov.ph/dist>
	Options +Indexes +Includes +FollowSymLinks +MultiViews
	AllowOverride All
	Require all granted
    </Directory>

    ErrorLog /var/www/log/error.log
    CustomLog /var/www/log/requests.log combined

    RewriteEngine on

    RewriteCond %{REQUEST_FILENAME} !.well-known/
    RewriteRule "(^|/)\.(?!well-known)" - [F]

    RewriteCond %{SERVER_NAME} =www.pips.da.gov.ph [OR]
    RewriteCond %{SERVER_NAME} =pips.da.gov.ph
    RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```

2. Install php.

```bash
sudo yum install php
```

Enable php packages required by Laravel.

- BCMath PHP Extension.
- Ctype PHP Extension.
- Fileinfo PHP extension.
- JSON PHP Extension.
- Mbstring PHP Extension.
- OpenSSL PHP Extension.
- PDO PHP Extension.

View more here: https://linuxstans.com/how-to-install-php-centos/

3. Install composer.

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '55ce33d7678c5a611085589f1f3ddf8b3c52d662cd01d4ba75c0ee0459970c2200a51f492d557530c71c15d8dba01eae') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```

Move the composer to the `/usr/bin` so you can easily access them using the command line.

```bash
sudo mv composer.phar /usr/local/bin/composer
```

4. Install and setup PostgreSQL

Follow the steps in https://www.hostinger.com/tutorials/how-to-install-postgresql-on-centos-7/ to install and setup postgres.

5. Install supervisord.



6. Install git

```
sudo yum install git
```

> Note: Add an SSH key to your Github account to be able to access your github account via command line.
> You may follow the instructions here: https://docs.github.com/en/authentication/connecting-to-github-with-ssh

7. Clone the repository using the command below:

```bash
git clone git@github.com:<username>/<repository> <folder_name>
```

Replace username with your github username, repository with the project repository, and the folder_name to the 
destination folder. You can also leave the folder_name blank and the folder will default to repository.

Example:

```bash
git clone git@github.com:mlab817/pipsv2.git pips
```

8. Install the dependencies.

```shell
cd <folder_name>
composer install
```

> Note: `composer install` is preferred over `composer updated` as composer update can update some 
> dependency versions and may cause version conflicts.

9. Configure the application.

```bash
# copy the env file
cp .env.example .env
```

After copying the `.env`, run the following commands:

```bash
# generate the app key
php artisan key:generate

# generate the JWT secret
php artisan jwt:secret

# create a symbolic link for the storage folder to the public folder to be able to be 
# accessed over the network
php artisan storage:link
```

Next, configure the `.env` file particularly the following:

```
# the command above will copy the existing env.example and rename it to .env
# open the file to edit
vi .env


APP_NAME=
APP_URL=

# enter MySQL credentials 
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=<name of database>
DB_USERNAME=<username>
DB_PASSWORD=<password>

# If you want to queue the jobs, set this to database. Else use sync.
QUEUE_DRIVER=database
```

10. Finish the backend setup.

```bash
php artisan migrate:fresh --seed # only run this command on development mode
php artisan optimize # cache files to speed up the app
```

11. Open the URL of the backend to verify if the setup worked correctly.