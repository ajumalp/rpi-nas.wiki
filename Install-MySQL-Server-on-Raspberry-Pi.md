 - [Click here to watch video :point_right:](https://youtu.be/yeghvogIVsM?t=472)
 - We are installing MariaDB Server actually. Which is almost similar to MySQL
 - To install MariaDB server, run below command 
```
sudo apt -y install mariadb-server
```
 - Once database is installed, we need to create a database user with password
 - To do this, run below commands 1/1 
```
sudo mysql --user=root
```
```
DROP USER 'root'@'localhost';
```
```
CREATE USER 'root'@'localhost' IDENTIFIED BY 'password';
```
```
GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost' WITH GRANT OPTION;
```