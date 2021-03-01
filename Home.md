
# Deploy a sample Photosite Application using Ruby on rails to AWS EC2 instance via Docker
* Introduction and purpose 
* Demonstration of application working
    * [Demonstration of photosite application and AWS S3 bucket service to store photo file](https://github.com/AmiBhadani/Photosite/wiki/Demonstration-of-photosite-application-and-AWS-S3-bucket-service-to-store-photo-file)
* Discussing of anything not working
* [Special issues](https://github.com/AmiBhadani/Photosite/wiki/Special-issues)

1.	Introduction and purpose
a.	Introduction- This is a simple photo sharing application using Ruby on rail. User can view the photo and comment on that photo by clicking on user name. This application is deployed to AWS EC2 instance using docker container.
b.	Using docker it is easy to run your application on any machine which has docker installed.
c.	Youtube link
2.	Demonstration of application working
a.	All the data used in this application is stored in Sqlite database except photos. Photos are stored in S3 bucket. We can access photos that are stored in s3 bucket using public link in code.
b.	Link->AWS S3 bucket service to store photo files.
Here are steps to create s3 bucket and use generated link.
1.	Create S3 bucket and give name.
![createbucketname]()
2.	Upload file on created bucket- once bucket is created, upload photos by clicking on upload file.
3.	Give permission – under the permission tab of bucket (click on bucket name and it will show tabs) generate policy for bucket. So we can use it public.
4.	Get the public link of an image in s3 bucket- click on image
Under overview tab copy object URL.
Check if link is working fine in new tab of browser.
Use this link in html.erb file of RoR application.

c.	Dockerize Photosite application
i.	Once the Docker is installed and running successfully in your machine, Create a docker file.
ii.	A Dockerfile is a way to describe a docker image that contains all the commands that you would need to install the programs and libraries.
iii.	Dockerfile starts with a basic image, in this case, we're using ruby:3.0.0-alpine and write the code to install all dependencies of the application to run successfully.
iv.	Build docker image-> After creating docker file build docker image using command docker build -t photosite-app .
v.	Run docker image and give name to docker container usind command : docker run -it -p 3000:3000 - -name photosite-container photosite-app
vi.	Push this container to docker hub
Create an account on docker hub.
Make repository in docker hub(here my repository name is photosite)
Log in to docker using docker login
Now push docker container to docker hub repository using command : docker push abhadani/photosite
After successfully pushed to docker container, image will be publicly available under your repository.
Users can pull the Photosite rail applications image to their computer and can run that application.
d.	Demonstration to EC2 instance
i.	Open amazon EC2 console
ii.	Click on launch instance
iii.	Select an Amazon Machine Image (AMI), select ubuntu 20.04 AMI
iv.	Select t2.micro instance type from list and click on next: Configure Instance Details.
v.	We are using default value for this step. Click on next: Add storage
vi.	Select default value of 8 GIB disk volume. Click on next:add tag
vii.	Click on next: configure security group
viii.	Choose review and launch
ix.	Choose launch
x.	Create new key value pair and launch instance
xi.	Download private key .pem file 
xii.	Install putty
xiii.	In putty gen , generate private key for downloaded public key .pem file and save it
xiv.	In AWS console select instance and assign it elastic IP by following steps
xv.	Open putty give it Host ip address and under SSH->auth->private key
xvi.	This will connect your server cmd to your machine you can access form your local machine.
xvii.	Now install docker in your server(ubuntu)-link to docker.com
xviii.	run docker container from docker repository using command $ sudo docker run -it -p 3000:3000 abhadani/photosite
xix.	link to website running perfect!

3.	D
4.	Special issues
a.	question: "what happens when an instance stops running?
Answer: when you stop instance or shut down your data is lost. Solution for this is create image(Amazon machine image -AMI) of that instance at this stage.It will freeze your data and save it to amazon S3 bucket as an AMI. When we run this image it will give us same instance with same configuration and data.


b.	Question: "what happens when you reboot an instance and what can you do?"
Answer: When we reboot an instance or stop instance the public IP assigned to that instance will be changed and this will be big problem when you work in team and you have to give public IP every time after reboot instance or stop instance.
Solution to this problem is that allocate elastic IP to EC2 instance. This will be static IP and remain same so you do not have to change every time after reboot instance.




