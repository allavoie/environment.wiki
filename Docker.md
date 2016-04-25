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
```