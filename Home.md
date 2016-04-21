# 精简centos7

需要一台centos7机器来定制iso文件。（跟要精简的iso版本要一致）

一、    建立build目录 ~/kickstart_build.
1.    建立子目录

~/kickstart_build

    +-- isolinux

    | +-- images

    | +-- ks

    | +-- LiveOS

    | +-- Packages

+-- utils

2.    从将所有centos镜像中的文件复制到~/kickstart_build/isolinux 目录

     cp /root/isofull/isolinux/* isolinux/ -a
     cp /root/isofull/.discinfo /root/isofull/.treeinfo isolinux/

3.    递归复制images目录到~/kickstart_build/isolinux/images 目录

     cp /root/isofull/images/* -a isolinux/images/

4.    复制LiveOS目录到~/kickstart_build/isolinux/LiveOS目录

      cp /root/isofull/LiveOS/* isolinux/LiveOS/ -a

5.    从repodata中复制comps.xml文件。这个文件的名字是一个版本号的十六进制字符串。

     /root/isofull/repodata/436345f4b666f0a461d479ccfabc2c22823d4f2173c2653e5250fea62f0afe98-c7-x86_64-comps.xml.gz  /root/kickstart_build 
     gzip-d  /root/isofull/repodata/436345f4b666f0a461d479ccfabc2c22823d4f2173c2653e5250fea62f0afe98-c7-x86_64-comps.xml .gz

6.    复制kickstart配置文件到 ~/kickstart_build/isolinux/ks下

    cp /root/anaconda-ks.cfg /root/kickstart_build/isolinux/ks/ks.cfg

7.    修改ks.cfg文件

    clearpart --none –initlabel   变为   clearpart --drives=sda --all –initlabel
    network  --hostname=localhost.localdomain变为   network  --device=lo --hostname=localhost.localdomain

 这里面的驱动配置反映的是当前工作的centos7的硬件配置，如果要安装的机器硬件配置与当前的硬件配置不同。你需要从新修改ks.cfg文件

二、    决定安装哪些包

~kickstart_build/comps.xml文件中定义了包名和他们的组。
ks.cfg文件将会列出那些是需要安装的包（%packages下面）包组前面需要添加一个@符号，把你要安装的包组和包的名字写在包列表中，如果你需要更加减少包的数量，建议不要使用包组，你也可以安装一个包组，并明确指定不要安装某些包。
一旦你决定你要安装哪些包，现在就应该把他们放在一起

三、    处理包

假设你需要至少安装@core包和@base包，你需要那些包组中的所有rpm包
一个办法是从comps.xml文件中获得包的列表，做为一个精简的系统，你需要所有的core包组，但是我更喜欢安装base包组。
我写了一个脚本来处理comps.xml文件，下载链接
http://www.smorgasbork.com/content/gather_packages.txt

在你运行该脚本之前，你需要安装一些Perl库xml::Simple库，但是需要跟多依赖
使用方式
/gather_packages.pl ~/kickstart_build/comps.xml   ~/kickstart_build/all_rpms ~/kickstart_build/isolinux/Packages  x86_64
gather_packages.pl comps文件路径 rpm包源目录 rpm包目的目录 系统架构
额外要安装的包
Eg.

./gather_packages.pl ../comps.xml ../all_rpms/ ../isolinux/Packages/ x86_64 kernel

如果要添加自己额外的安装包但是并没有在base和core组里，这时候需要复制到 ~/kickstart_build/isolinux/Packages 目录下

解决依赖关系
现在所有的base和core组的包都在~/kickstart_build/isolinux/Packages目录下，其他依赖的包也需要一块添加进去，我写了一个脚本在自动做这一步，下载链接
http://www.smorgasbork.com/content/resolve_deps.txt

~/kickstart_build/utils/resolve_deps.pl  ~/kickstart_build/all_rpms   ~/kickstart_build/isolinux/Packages    x86_64

测试依赖
    cd ~/kickstart_build/isolinux/Packages
    mkdir /tmp/testdb
    rpm --initdb --dbpath /tmp/testdb;rpm --test --dbpath /tmp/testdb -Uvh *.rpm

四、    创建安装源

cd ~/kickstart_build/isolinux
createrepo -g ~/kickstart_build/comps.xml  .

五、    建立iso文件

cd ~/kickstart_build
chmod 644 isolinux/isolinux.bin
mkisofs -o /root/custom.iso -b isolinux.bin -c boot.cat -no-emul-boot -boot-load-size 4 -V "centos 7 x86_64" -boot-info-table -R -J -v -T isolinux


可能产生的故障

1.dracut-initqueue[544]:warning dracut-initqueue timeout - starting timeout scripts


解决方式：
               vim isolinux.cfg
 将原来的 
     
label linux
  menu label ^Install CentOS 7
  kernel vmlinuz
  append initrd=initrd.img inst.stage2=hd:LABEL=CentOS\x207\x20x86_64 quiet
改为
label linux
  menu label ^Install CentOS 7
  kernel vmlinuz
  append initrd=initrd.img inst.stage2=hd:/dev/sr0 quiet

2，提示包不存在，但是包确实在Packages目录中

可能产生的原因

1.没有createrepo (没有更新repo)


删除包流程

1.选择必须安装的包{kernel，filesystem,bash,openssh-server,basesystem} 
2.将上面包依赖的包全部复制，
3.安装过程中会提示你还需要哪些包，复制过去就好







参考链接

http://www.smorgasbork.com/2014/07/16/building-a-custom-centos-7-kickstart-disc-part-1/







