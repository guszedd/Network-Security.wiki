The instructions here setup kodi in the client target (Docker container on Kali).
Follow the below:

```
$ mkdir $HOME/kodi
$ cd $HOME/kodi
$ git clone https://github.com/guszedd/Network-Security.git
$ cd Network-Security/dockerfile_client
$ sudo docker build --network host --tag kodi_client_img .
$ sudo docker run -it --name kodi_client --privileged -v /sys/fs/cgroup:/sys/fs/cgroup:ro --network host kodi_client_img
```

Then check IP address with `ifconfig` - The container's IP address in this example is `192.168.232.132`.

on the RPI run ` $ ssh -X root@192.168.232.132 `
the password of root is `toor`
and then run `$ kodi`

Navigate through Videos->Files->Add videos->Browse->UPnP devices->Selecet server (Kodi(Ubuntu))->Ok

<br>
<p align="center">
<img width="450" height="300" alt="client" src="https://user-images.githubusercontent.com/61943058/77812126-aa5e1b00-7075-11ea-956a-3a126b05552c.PNG">
</p>
<br>

Once the server device has been added, the desired media file from the server can be viewed in the client.

