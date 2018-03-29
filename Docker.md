```sh
sudo apt-get install docker.io
sudo gpasswd -a admin_user docker
docker images
docker ps
            -d    // detached
            -i     // input ON
            -t     // tty
            -a    // attach IN/OUT
            -rm  // clean up after each run
            -p    // port mapping in format hostPort:containerPort
            -e    // set environment variables

sudo docker exec -i -t key... bash // connect to an instance
docker ps;
docker logs -f idx 

// Real example
docker run --name some-mysql -e MSQL_ROOT_PASSWORD=mysecret -d mysql
docker ps
docker ls
docker images
docker run mysql
docker run --name test-mysql -e MSQL_ROOT_PASSWORD=mysecret -d mysql
docker stop test-mysql
docker rm test-mysql
docker run --name myadmin -d --link mysql_db_server:test-mysql -p 8080:80 phpmyadmin/phpmyadmin
docker run --detach --name=test-mysql --env="MYSQL_ROOT_PASSWORD=mypassword" --publish 3306:3306 mysql
docker stop test-mysql
docker rm test-mysql
docker run --name myadmin -d --link test-mysql:db -p 8080:80 phpmyadmin/phpmyadmin
```