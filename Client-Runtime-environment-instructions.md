The instructions here setup kodi in the client target (Docker container on Kali).

1. Install and setup clean image of Kali.
2. Install docker. _add command_
3. Create containers in the docker._add command_
4. Setup ssh/x11 dependency in the docker container
`$apt-get install openssh-server -y
$systemctl start ssh.service
$apt-get install --no-install-recommends xorg lxdm lxqt -y`
5. Add ssh to initd.conf file
`$echo "telnet                  stream  tcp     nowait  root    /usr/local/libexec/telnetd      telnetd" >> /etc/inetd.conf
$echo "telnet                  stream  tcp     nowait  root    /usr/sbin/telnetd`
6. Setup repository
`$sudo add-apt-repository ppa:team-xmbc/ppa`
7. Once Repo has been setup run the following to install kodi.
`$sudo apt-get update
$apt-get install kodi -y`


