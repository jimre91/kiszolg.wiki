0.feladat: ip configurálás

-ssh root@serverX
-nmtui 
	Edit connetcion
	Add
	   -el kell nevezni:exam
	ipv4 
	  -manual
	  -address:
	  -gateway:
	  -DNS server: 
-nmcli connection up Exam
-nmcli connection del AZ_ALAP

1.feladat: mariaDB

-systemctl status mariadb
	(itt ha ugy néz ki mintha hiba lenne akkor nincs fent)
-yum install mariadb
-yum install mariadb-servver
-systemctl status mariadb
	(elvileg most ugy néz ki mintha nem lenne hiba)
-lsblk 
	(kiválasztod az üreset,jelen esetben sdb)
-fdisk /dev/sdb
	(lsblk ha nincs változás akkor: partprobe)
-pvcreate /dev/sdb1
	(pvs talán lehet ellenõrizni)
-vgcreate "vg_mysql" /dev/sdb1
	(vgs parancsal lehet ellenõrizni asszm)

-lvcreate -n "lv_data" -L 1G "vg_mysql"
	(itt a macska körmök nem feltétlen kellenek szerintem)
-mkfs.btrfs -L mysql_data /dev/vg_mysql/lv_data
-mkdir /mnt/mysql
-mount /dev/vg_mysql/lb_data /mnt/mysql
-cat /etc/my.cnf | grep datadir
	(it kifogja adni h datadir=/var/lib/mysql    ez majd több helyre is kell)
-systemctl stop mariadb
	(nem tudom miért van itt alapbol nem is futatjuk ezt a szart)
-rsync -avAX /var/lib/mysql /mnt/mysql
	(itt gondolom az elso rész a cat miatt ez---ez a zh ba lehet h más)
-mkdir backup
-mv /var/lib/mysql /backup
	(ugyan az mint 3 parancsal ezelött)
-mysqldump -u root -p-all-databases > /backup/dump.sql
	(ez lehet h mv parancsal forditva van nemtudom, de akár az is lehet h nincs jentõsége melyik van elöbb)
-umount /mnt/mysql
-mount /dev/vg_mysql/lv_data /var/lib/mysql
	(elvileg itt is az kell ami a catan belül volt de nekem igy nem adta be csak akkor ha a mysql nem irtam a végére??nem tudom)
-systemctl start mariadb


2.feladat: apache,httpd

-ifconfig
	(inet utáni ip cimet kell megjegyezni: nalam 10.0.4.15)
-yum install httpd
	(értelem szerûen ennél és a kövinél minden yes , ha akarod -y kapcsoloval is mehet)
-yum group install 'Web Server'
	(mindenképpen macska körömbe kell irni mert 2 szó)
-systemctl is-enable httpd
	(igen vagy nem attól függ h kelle enable-re tenni, szerintem mindenképp kelleni fog)
-systemctl enable httpd
	(ezzel alapártelmezetként indul, elõzõ parancsal lehet ellenõrizni)
-systemctl status httpd
	(most fut-e? igen vagy nem)
-systemctl start httpd
	(elinditja ha nem futitt)
-firewall-cmd --add-service=http
	(ez nem biztos h kell, itthon nem kellett de orán sokszor csináltuk szoval ott lehet szar lesz)
-firewall-cmd --add-service=http --permanent
	(bootolásnál is igy legyen)
-apachectl garceful
-apachectl start
-pgrep httpd
	(ez valami számokat ir ,de az jó)

Elvileg lehet tesztelni mozzilaba azt az ip amit az elején kiirtunk

3.feladat: swap file ami 17m és alapból induljon a bootolásnal

-free -m 
	(itt elvileg látszik h nincs swap csatolva, lehet h a végén ezzel ellenörizni is lehet de nálam már valamiért volt alapból)
-dd if=/dev/zero of=/swapfile_neve bs=1M count=17
	(of utáni rész a swapfile neve, 17mb kell szoval elvileg a bs count igy jó)
mkswap /swapfile_neve
chmod 600 /swapfile_neve
vi /etc/fstab
	(itt be kell irni a legvégére egy uj sort h alapból is jó legyen a sor a következo: 
		/swapfile_neve swap swap    0   0 )


4.feladat: ssh jelszo nélkül

Abbül a userbõl amibõl jelszó nélkül akarunk menni a másikba
-ssh-keygen -t rsa
	(gerenárlja a privát meg publikus kulcs párt)
-ls -al .ssh/
	(elméletileg itt megjeleneik a két kulcs)
-ssh test2@10.0.4.15 mkdir -p .ssh 
	(ahova be akarok lépni@ ifconfigból kinézett ip nálam 10.0.4.15)
-cat .ssh/id_rsa.pub | ssh 'cat >> .ssh/authorized_keys'
	(elvileg itt már müködik)
- ssh test2@10.0.4.15 "chmod 700 .ssh; chmod 600 .ssh/authorized_keys"

Masik megoldás:
ssh-copy-id test2@10.0.4.15
	
6. feladat: /home melyik szeoktoron végzõdik 

-lsblk
	(meg nézem hol van a /home nalam az sda2)
-fdisk /dev/sda
	(sda mert abból jön ki az sda2...innen leolvasod a számot)
-vi valaszok.txt
	(beleirod és back :wq val mented)

7.feladat: shell cuccokba szavak keresése

-mkdir /feladat
-mount /exam-common/VBoxGuestAddition.iso /feladat
	(mit? hova?)
-yum install mc
-mc
	Parancsok --> Fájl keresés: -kezdõkönyvtár: /feladat
				    -fajlnév: *.sh (minden shell file)
				    -tartalom: amit keresek
						
