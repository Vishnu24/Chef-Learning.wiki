[Installing chef server and client](http://boomboomboom.biz/blog/2011/12/11/installing-chef-client-and-chef-server/)

[Chef Server Introduction](http://gettingstartedwithchef.com/introducing-chef-server.html)

[Getting started with chef server](http://gettingstartedwithchef.com/introducing-chef-server.html)

Commands 

[Configure Knife](http://leopard.in.ua/2013/02/17/chef-server-getting-started-part-1/)

[Configuration2](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-chef-12-configuration-management-system-on-ubuntu-14-04-servers)

[Finaliza Configuration](https://www.digitalocean.com/community/tutorials/how-to-install-a-chef-server-workstation-and-client-on-ubuntu-vps-instances)


 $ knife configure -i
      Overwrite /root/.chef/knife.rb? (Y/N) y
      Please enter the chef server URL: [https://test.example.com:443] https://chef-server.example.com:443/
      Please enter a name for the new user: [root] knife-user1
      Please enter the existing admin name: [admin] Enter
      Please enter the location of the existing admin's private key: [/etc/chef-server/admin.pem] ~/.chef/admin.pem
      Please enter the validation clientname: [chef-validator]
      Please enter the location of the validation key: [/etc/chef-server/chef-validator.pem] ~/.chef/chef-validator.pem
      Please enter the path to a chef repository (or leave blank):
      Creating initial API user...
      Please enter a password for the new user:
      Created user[knife-user1]
      Configuration file written to /root/.chef/knife.rb