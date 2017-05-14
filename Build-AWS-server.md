Create server in aws

Apache2
$ sudo apt-get install apache2

Mysql 5
$ sudo apt-get install mysql-server mysql-client

PHP5
$ sudo apt-get install php5 php5-common

connect Apache and PHP
$ sudo apt-get install libapache2-mod-php5

connet PHP and Mysql
$ sudo apt-get install php5-mysql

Restart apache and mysql
$ sudo /etc/init.d/apache2 restart

$ sudo /etc/init.d/mysql restart

Confirm apache server and mysql server
$ sudo netstat -atp | grep apache2

$ sudo netstat -atp | grep mysqld

Check your web server in a web browser
http://ip_address/phpinfo.php