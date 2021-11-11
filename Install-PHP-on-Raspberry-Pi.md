 - [Click here to watch video :point_right:](https://youtu.be/yeghvogIVsM?t=389)
 - To install PHP, run below command 
```
sudo apt -y install php libapache2-mod-php
```
 - To check PHP is installed properly, we need to add a file, index.PHP in `/var/www/html/` folder
 - To add this file, first move to this folder with below command 
```
cd /var/www/html/
```
 - then run command 
```
sudo nano index.php
```
 - Now type the below sample php data and save the file 
```php
<?php echo "This is a test message"; ?>
```
 - Hit `Ctrl+X` on keyboard to save the file and press enter key 
 - To test PHP installation, open `http://<rpi ip address>/index.php` on browser
 - In my case it is, 
```
http://192.168.1.5/index.php
```
 - You will notice the above message `This is a test message` which means, you have installed php successfully
