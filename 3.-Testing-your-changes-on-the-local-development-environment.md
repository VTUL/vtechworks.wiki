## Get the latest code 

From vtlibans_dspace/dspace on your local host:
```
cd dspace
git checkout dspace-5_x
git pull
```

Note that for now it's fine to make changes to the branch dspace-5_x -- you need not create new branches until you're comfortable with it. We will nail down a better workflow later.


## Make changes

Make changes to the code. 


## Rebuild the code with your changes incorporated


Still from vtlibans_dspace/dspace on your local host:
```
mvn package -Denv=dspacedevvm.local.vt.edu -Dmirage2.on=true
```

OR if you have installed all the [mirage2 prerequisites](https://github.com/DSpace/DSpace/tree/master/dspace-xmlui-mirage2) locally, https://github.com/DSpace/DSpace/tree/master/dspace-xmlui-mirage2#installation (faster):
```
mvn package -Denv=dspacedevvm.local.vt.edu -Dmirage2.on=true -Dmirage2.deps.included=false
```

OR if you made changes to core DSpace classes, you may wish to build the code with the following command instead, which will also run the [DSpace Unit Tests](https://wiki.duraspace.org/display/DSPACE/DSpace+Testing)
```
mvn package -Denv=dspacedevvm.local.vt.edu -Dmirage2.on=true -Dmaven.test.skip=false
```


## Change to the vtlibans_dspace directory and restart vagrant

```
cd .. 
vagrant up
```

## Change to the dspace directory and resynchronize the built code on your local host to the virtual machine
```
cd dspace 
vagrant rsync
```

## Connect to your virtual machine
Change to vtlibans_dspace on your local host and connect to your VM. :
```
cd ..
vagrant ssh
```

## Stop Tomcat, deploy new code, restart Tomcat. 

From your VM:
```
sudo /usr/sbin/service tomcat7 stop
cd /usr/share/tomcat7/src/git/DSpace/dspace/target/dspace-installer
sudo ant update
sudo chown -R tomcat7:tomcat7 /dspace
sudo /usr/sbin/service tomcat7 start
```


You can view your installation at http://192.168.60.4

## Test

Your repository will be available again shortly at http://192.168.60.4. Test everything.
