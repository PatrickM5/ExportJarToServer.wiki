# Steps to export Jar to server.


1. Clean and build your java project, then package your new Jar
2. Copy your Jar File to your server home folder or any folder of your choice eg. 
    `scp -r -P 3000 C:/pathtoyourpcjarfile/file.jar username@destination_address:/home/username/foldername/jars`
3. Transfer your file from the your home folder to server system folder eg. 
   `sudo scp -r /home/username/foldername/jars/file.jar /opt/systems/bin/`
    Now you have your file in systems Folder
4. Stop the service eg `sudo systemctl stop test.service`
5. Update your Service File (this line  `ExecStart=/usr/lib/jvm/java-1.8.0-openjdk/bin/java -jar /opt/systems/bin/test-1.0.0.jar -Xms2G -Xmx8G` like in example service)  to use your new Jar
6. After the update, restart httpd with `sudo systemctl daemon reload`
7. Finally restart your service eg `sudo systemctl start test.service`. 
8. Check to see if the service is running as it should be using the `systemctl` commands eg `sudo systemctl status test.service`

### Example Service File 

`[Unit]`

`Description=test.Service`

`After=network.target`

`After=systemd-user-sessions.service`

`After=network-online.target`

`[Service]`

`User=root`

`Type=simple`

`ExecStart=/usr/lib/jvm/java-1.8.0-openjdk/bin/java -jar /opt/systems/bin/test-1.0.0.jar -Xms2G -Xmx8G`

 `ExecStop=/usr/bin/kill -9  systemctl stop test.service --property MainPID | grep -o '[[:digit:]]*'`


`[Install]`

`WantedBy=multi-user.target`




