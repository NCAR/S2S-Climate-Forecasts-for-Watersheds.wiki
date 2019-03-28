# Notes

## restarting shiny server on hydro-c1-web

1. become 'hydrofcst' (runas hydrofcst <yourshellchoice>)
2. hydrofcst@hydro-c1-web:~$ sudo /bin/systemctl restart shiny-server.service

You can use the following commands for systemctl: start stop restart status
And note the "sudo /bin/systemctl" part is important syntax.

