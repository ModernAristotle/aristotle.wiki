## Dev machine Setup

* Install Mysql
    - create a Database name aristotle, select default collation as utf8-default collation
    - create username/password : aristo/pa$$w0rd
    - Make sure above user have access to aristotle database.

    GRANT ALL privileges ON aristotle.* TO 'aristo'@'localhost' IDENTIFIED BY 'pa$$w0rd';
    FLUSH PRIVILEGES;

* Install Java/Jdk 1.8
    - Make sure you are using java 1.8 on command prompt as well as in eclipse or any other editor
    