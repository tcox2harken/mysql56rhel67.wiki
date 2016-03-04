





# background material

https://dev.mysql.com/doc/refman/5.6/en/linux-installation-rpm.html
https://dev.mysql.com/doc/refman/5.6/en/postinstallation.html - maybe unneeded
https://dev.mysql.com/doc/refman/5.6/en/data-directory-initialization.html - think this is done already by the yum install
https://dev.mysql.com/doc/refman/5.6/en/default-privileges.html

# get rpm.tar
on windows jump box - download the rpm.tar
`wget https://dev.mysql.com/get/Downloads/MySQL-5.6/MySQL-5.6.29-1.el6.x86_64.rpm-bundle.tar`

on windows jump box - copy the tar to the db server:
`scp  My*.tar stagedb:/home/<your home dir>/`

on database box - untar
`tar -xvf MySQL-5.6.29-1.el6.x86_64.rpm-bundle.tar`

#install rpm
on database box - install
`sudo yum -y install My*.rpm`

start the service
`sudo service mysql start`

check the process

```
[<user_name>@<server_name> var]$ ps -Af | grep mysq
root     18018     1  0 Mar02 ?        00:00:00 /bin/sh /usr/bin/mysqld_safe --datadir=/var/lib/mysql --pid-file=/var/lib/mysql/<server_name>.pid
mysql    18119 18018  0 Mar02 ?        00:00:18 /usr/sbin/mysqld --basedir=/usr --datadir=/var/lib/mysql --plugin-dir=/usr/lib64/mysql/plugin --user=mysql --log-error=/var/lib/mysql/<server_name>.err --pid-file=/var/lib/mysql/<server_name>.pid
```

stop the service 
`sudo service mysql stop`

# fix passwords

The rpm install sets some random passwords. Reset the passwords with these steps

start the service without any passwords enabled and reset all root passwords

```
sudo su - mysql
mysqld_safe --skip-grant-tables &
mysql
UPDATE mysql.user SET Password=PASSWORD('') WHERE User='root';
FLUSH PRIVILEGES;
quit;
#stop the service
kill %1
exit #stop being user 'mysql'
```

# configure the mysql service for autostart and start it
back in your own user bash session:
```
sudo chkconfig mysql on
sudo service mysql start
```

# test the server
```
mysql -uroot
SET PASSWORD = PASSWORD('');
use test;
create table test_table (id INT, name VARCHAR(30));
insert into test_table values (1, 'bob');
select * from test_table;
drop table test_table;
```

# here's how to erase the installation and start over
```
sudo service mysql stop
sudo rpm -e $(rpm -qa 'MySQL*')
sudo rm -rf /var/lib/mysql
```