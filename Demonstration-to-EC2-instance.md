### Steps to create EC2 instance and deploy application on server
* Open amazon AWS EC2 console.
* Click on launch instance.

  * ![launch instance](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/1ec2launch.png)

* Select an Amazon Machine Image (AMI), ubuntu 20.04 .

  * ![ubuntu image](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/2ec2ubuntu.png)

* Select t2.micro instance type from list and click on next: Configure Instance Details.

  * ![step2](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/3ec2step2.png)

* We are using default value for this step. Click on next: Add storage

  * ![step3](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/4ec2step3.png)

* Select default value of 8GIB disk volume. Click on next: add tag

  * ![step4](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/5ec2step4.png)

* Click on next: configure security group

  * ![step5](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/6ec2step5.png)

* Choose review and launch

  * ![step6](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/7ec2step6.png)

* Choose launch
  
  * ![launch](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/8ec2step7.png)
 
* Create new key value pair and launch instance 
* Download private key *.pem file 

  * ![key](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/9ec2appkey.png)

  * ![view launch](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/10ec2viewlaunch.png)


* Install putty on local machine.
* In putty-gen, generate private key for downloaded *.pem file and save it.

  * ![gen key](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/11ec2puttygen%20key.png)

  * ![save key](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/12ec2puttygen%20key1.png)

* In AWS console select instance and assign elastic IP by following steps:

  * ![elastic ip](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/13ec2allocate%20eip.png)

  * ![list of elastic ip](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/14ec2allocate%20eip1.png)

  * ![asossiate](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/15ec2asossiate.png)

  * ![eip instance](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/16ec2eip%20in%20instance.png)

* In AWS console set security group as below:

  * ![inbound rule](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/17.1ec2inbound.png)

  * ![edit inbound rule](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/17.2ec2edit%20inbound%20rule.png)

  * ![save inbound rule](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/17.3ec2save%20inbound%20rule.png)

* Open putty and enter Host ip address and select SSH from left side panel, than select "auth" and browse to add the private key.

  * ![putty](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/17ec2putty.png)

  * ![puttyauth](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/18ec2putty%20auth.png)


* Now you should be connected to server and access it.

  * ![putty ubuntu](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/19ec2cmd%20ubuntu.png)

  * ![cmd](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/20ec2cmd%201.png)

  * ![server aptget cmd](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/20ec2cmd%20aptget%20update.png)


* Now install docker in your server(ubuntu)- [steps to install docker in ubuntu](https://docs.docker.com/engine/install/ubuntu/)
  * after installation of docker in ubuntu you should be able to access docker commands. For example, docker ps 

  * ![cmd docker ps](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/22ec2docker%20ps%20a.png)  

* On server run docker container from docker repository using command `$ sudo docker run -it -p 3000:3000 abhadani/photosite`

  * ![docker rrun on server](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/23ec2docker%20run.png)

* link to website running perfect!

  *![running website](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/25ec2run%20on%20server.png)
