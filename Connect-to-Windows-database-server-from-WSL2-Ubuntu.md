In WSL2 you need to use host IP to connect

to get host IP

`grep nameserver /etc/resolv.conf | awk '{print $2}'`

then you need to allow TCP 5432 inbound Rules in 'Windows Defender Firewall with Advanced Security'

then update .env file `DATABASE_URL` to host IP to connect to Windows database

If getting an error on `pg_hba.conf` authentication, please update the file to contain the IP address listed in the error and allow WSL2 to authenticate and connect

`host    all             all             x.x.x.x/32       md5`