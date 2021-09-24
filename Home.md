Welcome to the - wiki!

【suse nfs】
1.安装服务：
  zypper install nfs-kernel-server
2.启动与设置：
  sudo systemctl enable rpcbind.service
  sudo systemctl start rpcbind.service
  sudo systemctl enable nfsserver.service
  sudo systemctl start nfsserver.service
3.安装客户端：
  zypper install nfs-client
4.修改exports:
 1):vim /etc/exports
 2):修改内容
   /home/nfs/data           192.168.192.192(rw,sync,no_root_squash,no_subtree_check)
   /var/nfs/tmp        192.168.192.192(rw,sync,no_subtree_check)
 3)配置生效：
   exportfs -a
5.挂载：
  1.服务端创建目录：
   mkdir /home/nfs/data
   mkdir /var/nfs/tmp
  2.挂载目录：
    mount  192.168.192.192:/home/nfs/data /mnt/nfs/home
    mount  192.168.192.192: /var/nfs/tmp /mnt/nfs/var/nfs

  

