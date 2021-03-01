## Demonstration to EC2 instance
* Open amazon EC2 console
* Click on launch instance
* Select an Amazon Machine Image (AMI), select ubuntu 20.04 AMI
* Select t2.micro instance type from list and click on next: Configure Instance Details.
* We are using default value for this step. Click on next: Add storage
* Select default value of 8 GIB disk volume. Click on next:add tag
* Click on next: configure security group
* Choose review and launch
* Choose launch
* Create new key value pair and launch instance
* Download private key .pem file 
* Install putty
* In putty gen , generate private key for downloaded public key .pem file and save it
* In AWS console select instance and assign it elastic IP by following steps
* Open putty give it Host ip address and under SSH->auth->private key
* This will connect your server cmd to your machine you can access form your local machine.
* Now install docker in your server(ubuntu)-link to docker.com
* run docker container from docker repository using command $ sudo docker run -it -p 3000:3000 abhadani/photosite
* link to website running perfect!