# docker-nginx-lab

1.Install Docker
```bash
sudo apt update
sudo apt install docker.io -y
```
----
2.Start Docker
```bash
sudo systemctl start docker
sudo systemctl enable docker
```
Check Status:
```bash
sudo systemctl status docker
```
----

3.Test Docker
```bash
docker --version
```
-----

4. Run Container
```bash
docker run hello-world
```

----

5.Run Nginx in Docker
```
docker run -d -p 8080:80 nginx
```
-----
6.Open port 8080 in Azure
----
7.Access in Browser
```
http://<public-ip>:8080
```

-----

Commands Used
```
docker ps

docker logs <container-id>

docker exec it <container-id> bash

docker stop <container-id>

docker start <container-id>

docker rm -f <container-id>
