To install Nebula:

yum install epel-release wget rsync ntp vim screen ethtool iftop sysstat iotop telnet ntp ntpdate ntp-doc net-tools iptables-services -y;

If ntp will not available for almalinux 9 and rocky linux 9:

Follow this:   https://www.liquidweb.com/kb/ntp-server-on-linux-almalinux/

yum upgrade kernel* openssl* openssh* -y; yum update -y;

Reboot the server once
reboot -f

cat << EOT > /etc/yum.repos.d/opennebula.repo
[opennebula]
name=OpenNebula Enterprise Edition
baseurl=https://1e4dc406:m2UU4UmU@enterprise.opennebula.io/repo/6.4.5/AlmaLinux/$releasever/$basearch
enabled=1
gpgkey=https://downloads.opennebula.io/repo/repo.key
gpgcheck=1
repo_gpgcheck=1
EOT

cat << EOT > /etc/yum.repos.d/passenger.repo
[passenger]
name=passenger
baseurl=https://oss-binaries.phusionpassenger.com/yum/passenger/el/$releasever/$basearch
repo_gpgcheck=1
gpgcheck=0
enabled=1
gpgkey=https://oss-binaries.phusionpassenger.com/auto-software-signing-gpg-key.txt
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
EOT

grep "SELINUX=" /etc/selinux/config | grep -v '#'
systemctl stop firewalld; systemctl disable firewalld


NOTE: Have to install mysql before installing open nebula-to resolve libmysqlclient21.s0 but mysql_5.6 doesn’t supported libmysqlclient21.s0 thus have to install mysql_8

“you can try an older version of OpenNebula, such as 6.2 or 5.12, which might have more stable repository support.”

yum -y install opennebula opennebula-sunstone opennebula-gate opennebula-flow
yum install httpd httpd-tools mod_ssl mod_passenger memcached

To install mysql 5.6 refer below docs:

[Install Mysql 5.6 in EPEL_9](https://docs.google.com/document/d/1GVv1_6mITpxkr-g9FAbwUrjo80Tk5LzxpvfvJwnhR0o/edit)

 or install mysql 8 using below command:

yum install http://dev.mysql.com/get/mysql-community-release-el7-5.noarch.rpm; yum install mysql mysql-server

yum install nfs-utils
yum install python3

NOTE: Don’t copy from the other distro 7 operating system as there were many dependencies, thus copy from 10.10.21.80-alma_linux_9

copy /etc/one - from 10.10.21.80
copy /etc/httpd - from 10.10.21.80
copy /var/lib/one/remotes - from 10.10.21.80
copy /etc/my.cnf - from 10.10.21.80

Execute this commands on mysql:

mysql> CREATE USER 'oneadmin' IDENTIFIED BY '<thepassword>';
Query OK, 0 rows affected (0.00 sec)
mysql> GRANT ALL PRIVILEGES ON opennebula.* TO 'oneadmin';
Query OK, 0 rows affected (0.00 sec)


fix /etc/one/oned.conf with new database and its credentials
fix config file inside /etc/one/ for bindings etc., also ssl config in /etc/one/sunstone-server.conf (search with IP to identify files with binding definitions)
fix config files inside /etc/httpd/ for setup new domain, ssl etc. for the env

fix /etc/exports file by adding the appropriate subnet and share folder (check file on server 10.10.21.80 for reference)



[root@SPK-D-0797 ~]# cat /etc/exports
/var/lib/one/ 10.10.21.0/255.255.255.0(rw,sync,no_subtree_check,no_root_squash)
/var/lib/one/ 172.16.238.0/255.255.255.0(rw,sync,no_subtree_check,no_root_squash)


systemctl start nfs-server
systemctl enable nfs-server

create DNS record for the new subdomain setup for sunstone and create a bond/assign the IP to the Nebula Host from the VLAN created in open nebula

Enable and start all services installed in the above steps to start on boot

login crednetials will be inside the file /var/lib/one/.one/one_auth (username:password)

Post login if the page just keep on loading check httpd error log file there will be an error like
[Tue Nov 23 17:19:34.210151 2021] [core:error] [pid 6163:tid 139908641691392] [client 10.10.21.1:58238] AH00037: Symbolic link not allowed or link target not accessible: /usr/lib/one/sunstone/public/dist/main.js, referer: https://groot.e2enetworks.net/

got to the location /usr/lib/one/sunstone/public/dist/, you will see main.js will be a symlink
main.js -> /var/lib/one/sunstone/main.js
remove the symlink and copy the actual file from /var/lib/one/sunstone/main.js

root@SPK-D-0797 ~]# cd /usr/lib/one/sunstone/public/dist/
[root@SPK-D-0797 dist]# ls -la main.js
lrwxrwxrwx 1 root root 29 Nov 23 13:17 main.js -> /var/lib/one/sunstone/main.js
[root@SPK-D-0797 dist]# unlink main.js
[root@SPK-D-0797 dist]# cp /var/lib/one/sunstone/main.js .

[root@SPK-D-0797 dist]# ls -la main.js
-rw-r--r-- 1 root root 7577552 Nov 23 17:28 main.js

Try reloading the page again it should work now.

Add the Host by manual processing, refer below:

[Manual Host Processing on RockyLinux 9](https://docs.google.com/document/d/1ezvGMg5-rchB8buHb8WJL9PhHh4_o8mMiOHbI6elXcg/edit)

Deploy the VM and test the Host!… Hurray you have setup Opennebula on EPEL_9!!!...

Contact Surya Loganathan(8072921557) for any doubts about this documentation.


ERRORS:

To Install HTTPD and its dependencies

yum install httpd httpd-tools mod_ssl mod_passenger memcached

Whenever you face the errors:

httpd: Syntax error on line 56 of /etc/httpd/conf/httpd.conf: Syntax error on line 1 of /etc/httpd/conf.modules.d/00-brotli.conf

Execute this:

Yum install automake libtool core-utils

And follow this document

https://github.com/kjdev/apache-mod-brotli

httpd: Syntax error on line 56 of /etc/httpd/conf/httpd.conf: Syntax error on line 1 of /etc/httpd/conf.modules.d/00-lua.conf: Cannot load modules/mod_lua.so into server: liblua-5.1.so: cannot open shared object file: No such file or directory

Execute this:

dnf install compat-lua-libs

httpd: Syntax error on line 56 of /etc/httpd/conf/httpd.conf: Syntax error on line 1 of /etc/httpd/conf.modules.d/00-ssl.conf: Cannot load modules/mod_ssl.so into server: libssl.so.10: cannot open shared object file: No such file or directory

Execute this:

wget https://rpmfind.net/linux/centos/8-stream/AppStream/x86_64/os/Packages/compat-openssl10-1.0.2o-4.el8.x86_64.rpm

rpm -ivh [compat-openssl10-1.0.2o-4.el8.x86_64.rpm](https://rpmfind.net/linux/centos/8-stream/AppStream/x86_64/os/Packages/compat-openssl10-1.0.2o-4.el8.x86_64.rpm)