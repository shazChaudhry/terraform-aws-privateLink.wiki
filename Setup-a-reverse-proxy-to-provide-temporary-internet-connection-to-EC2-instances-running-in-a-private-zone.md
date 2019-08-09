Use this reverse proxy for EC2 instances that are in a private zone with no connection to internet but require temporary internet access during development phase. 

The idea is that a remote machine connects to the squid proxy running on your local machine in order to install necessary packages. In the example below fio was installed on a remote machine for benchmarking disk I/O.

This reverse proxy can also be used for installing packages such as pgadmin or jupyter-hub during development phase

#### Open a terminal and start squid container
`docker-compose up`

#### open a new terminal and connect to reverse proxy on localhost. The <HOST> here is the remote machine IP
```
ssh -R 19999:localhost:3128 <HOST>
sudo su -
vi /etc/apt/apt.conf.d/squidProxy
- Acquire::http::Proxy "http://localhost:19999";

apt-get update
install packages:
- apt-get install fio
- fio --help

export variables if you would like to use things like wget:
- export http_proxy=http://localhost:19999
- export https_proxy=http://localhost:19999
- export ftp_proxy=http://localhost:3128
```

#### Reference:
- [sameersbn/docker-squid](https://github.com/sameersbn/docker-squid)
