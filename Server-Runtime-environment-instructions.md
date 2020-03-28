The instructions here setup kodi in the server target (Docker container on Kali).
Follow the below:

```
$ mkdir $HOME/kodi
$ cd $HOME/kodi
$ git clone https://github.com/guszedd/Network-Security.git
$ cd Network-Security/dockerfile_server
$ sudo docker build --network host --tag kodi_server_img .
$ sudo docker run -it --name kodi_server --privileged -v /sys/fs/cgroup:/sys/fs/cgroup:ro --network host kodi_server_img
```

Then check IP address with `ifconfig` - The container's IP address in this example is `192.168.232.132`.

on the RPI run ` $ ssh -X root@192.168.232.132 `
the password of root is `toor`
and then run `$ kodi`

Name the server Kodi by Settings->Services->General->Edit 'device name'. In this case the name is 'Kodi(Ubuntu)'. 

To setup the connection between the applications, navigate through Settings->Services->UPnP/DLNA->Turn on 'Share my libraries'

<br>
<p align="center">
<img width="450" height="350" alt="server" src="https://user-images.githubusercontent.com/61943058/77812150-d4174200-7075-11ea-9497-6e31765b4404.PNG">
</p>
<br>

Now add files by navigating through Videos->Files->Add videos->Browse->C:\->Select required media file by either copying or mounting to the server->Ok

The 'Set content' window appears-> Select 'This directory contains'-> Choose type of media file('Movies' in this case)

'The Movie Database' will be automatically selected as scrapper. Select settings-> Turn on 'Enable Fanart','Enable Trailer'(If you require the trailer) and customize accordingly->Ok.

<br>
<p align="center">
<img width="450" height="400" alt="scrape" src="https://user-images.githubusercontent.com/61943058/77813543-de3e3e00-707f-11ea-9153-d20558e341ae.PNG">
</p>
<br>

Press 'yes' in the next 'change content ' window to scrape content to library.

Now the desired library and media will be present in the server.


