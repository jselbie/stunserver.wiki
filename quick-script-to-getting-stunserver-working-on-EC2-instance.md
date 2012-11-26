Following steps work for Ubuntu server on EC2

> sudo apt-get update
>
> sudo apt-get install g++
>
> sudo apt-get install git
>
> sudo apt-get install make
>
> sudo apt-get install libboost-dev
>
> sudo apt-get install libssl-dev

> git clone https://github.com/jselbie/stunserver

> cd stunserver
>
> make

> ./stuntestclient (confirm all pass)

> sudo cp stunclient /usr/bin/stunclient
>
> sudo cp stunserver /usr/bin/stunserver
>

edit /etc/rc.local to launch /usr/bin/stunserver&

reboot via control panel

