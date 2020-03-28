The instructions here setup kodi in the client target (Docker container on Kali).

1. Install and setup clean image of Kali.
2. Install docker.
3. Build and run a container in the docker.
4. Setup ssh/x11 dependency in the docker container to setup and run kodi.`$apt-get install openssh-server -y`
5. Setup repository and install kodi `$ apt-get install kodi -y`
6.Obtain client IP address using `ifconfig`
7. ssh into client from a different window.
`ssh -X root@<Ipofclient>` 
8. Open kodi `kodi`
9. Navigate through Videos->Files->Add videos->Browse->UPnP devices->Selecet server (Kodi(Ubuntu))->Ok
10. View media files from server.

