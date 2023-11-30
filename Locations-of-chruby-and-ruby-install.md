### Discovery for locations to copy `chruby` and `ruby-install` from

```text
root@770a4c69e1bb:~# chruby 3.1.2
root@770a4c69e1bb:~# which ruby
/opt/rubies/ruby-3.1.2/bin/ruby

root@770a4c69e1bb:~# chruby 2.7.1
root@770a4c69e1bb:~# which ruby
/opt/rubies/ruby-2.7.1/bin/ruby

root@770a4c69e1bb:~# ls /opt
openssl-1.1.1q	rubies

root@f81da7cc9687:~# cat .dde.rc/003-chruby-activation.sh
source /usr/local/share/chruby/chruby.sh
source /usr/local/share/chruby/auto.sh

root@f81da7cc9687:~# ls /usr/local/share/
ca-certificates  chruby  doc  fonts  man  ruby-install

root@f81da7cc9687:~# ls /usr/local/share/chruby/
auto.sh  chruby.sh

root@f81da7cc9687:~# ls /usr/local/share/ruby-install/
checksums.sh  jruby	  mruby		      rbx   ruby-install.sh   system.sh    truffleruby-graalvm	versions.sh
functions.sh  logging.sh  package_manager.sh  ruby  ruby-versions.sh  truffleruby  util.sh


root@f81da7cc9687:~# echo $PATH | tr ":" "\n"
/opt/rubies/ruby-2.7.1/bin
/usr/local/sbin
/usr/local/bin
/usr/sbin
/usr/bin
/sbin
/bin


root@f81da7cc9687:~# echo $PATH | tr ":" "\n"
/opt/rubies/ruby-2.7.1/bin
/usr/local/sbin
/usr/local/bin
/usr/sbin
/usr/bin
/sbin
/bin


root@f81da7cc9687:~# type ruby-install
ruby-install is /usr/local/bin/ruby-install

root@f81da7cc9687:~# ls -l /usr/local/bin/ruby-install
-rwxr-xr-x 1 root root 1657 Nov 30 06:57 /usr/local/bin/ruby-install

root@f81da7cc9687:~# ls /usr/local/bin
chruby-exec  ruby-install
```