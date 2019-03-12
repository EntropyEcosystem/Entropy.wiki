### Available options

You have two options to install the FIWARE components in your own scenario

* Use the ready-to-go virtual machine
* Install the fiware components manually

Moreover, in this [link](https://umubox.um.es/index.php/s/3Bcj7V8m7NlAqSX) you can download simple Java examples of the most common operations with these FIWARE components.

### Virtual Machine

In case you need a quick deployment of the FIWARE components, you can download a virtual service (.ova) in this [link](https://drive.google.com/open?id=0B5tHMNY5QTTIbFBVRmwwdFdfQVU). Such a service comprises the following components:

* CentOS 6.7
* Fiware Orion Context Broker (OCB) v. 1.3.0
* Fiware COMET STH updated on Sep. 2016.

It also includes two different users (nick/password):
* root/fiware
* fiware/fiware

Both FIWARE components  (OCB, STH) are configured as services that should start whenever the machine is launched.

### Manual installation

### Requirements
 * Install docker

### STEP1

 * create a folder and name it 'fiware'
 * create an empty file with the filename docker-compose.yml inside the folder 'fiware' 
 * Inside 'docker-compose.yml' file paste the follow text
```
mongo:
  image: mongo:3.2
  command: --nojournal
orion:
  image: fiware/orion
  links:
    - mongo
    - fiware-sth-comet
  ports:
    - "1026:1026"
  command: -dbhost mongo
fiware-sth-comet:
  image: telefonicaiot/fiware-sth-comet
  links:
    - mongo
  ports:
    - "8666:8666"
  environment:
    - STH_HOST=0.0.0.0
    - DB_URI=mongo:27017
```

### STEP2

 * Configure the iptables so as 8666 port to be accessible:
```
> iptables -A INPUT -p tcp -m tcp --dport 8666 -j ACCEPT
```

### STEP3
 
 * Move to fiware folder and run:
``` 
> sudo docker-compose up
```

### STEP4
  
 * Fill both mongo databases (orion mongo and comet mongo dbs) with sample data:
```
> python main_csv.py  (so as to import data)
> python read_comet.py (so as to get historic data)
```
Note: check OCB_gateway.py ocb_ip value

### STEP5 (optional)
   
 * Check comet mongo for introduced values:
```
> docker ps
> docker exec -it 4f05f0510dc4 bash
```
   
 * Inside container explore mongo
```
> mongo
> show databases;
> use dbname;
> db.getCollectionNames();
```
   
   
Note: if you want to stop and remove containers use:
``` 
> docker stop $(docker ps -a -q)
> docker rm $(docker ps -a -q)
```
