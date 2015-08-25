### Instructions to check out latest merged version of GitHub repository and view on virtual machine.

## Get the latest code 

From vtlibans_dspace/dspace on your local host:
```
cd dspace
git checkout dspace-5_x
git pull
cd ..
```
## Rebuild the code with these changes

Still from vtlibans_dspace/dspace on your local host:
```
mvn package -Denv=dspacedevvm.local.vt.edu -Dmirage2.on=true
```

```
cd .. #move to vtlibans_dspace folder 
vagrant up
```
## Resynchronize the built code on your local host to the virtual machine
From vtlibans_dspace/dspace on your local host:
```
vagrant rsync
```

## Connect to your virtual machine
Connect to your VM. From vtlibans_dspace on your local host:
```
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

## Reindex Solr, which may be necessary to see items

```
cd /dspace/bin/dspace
sudo -u tomcat7 ./dspace index-discovery -b
```
