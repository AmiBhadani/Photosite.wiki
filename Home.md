
# Deploy a sample Photosite Application using Ruby on rails to AWS EC2 instance via Docker
* Introduction and purpose 
* Demonstration of application working
    * [Demonstration of photosite application and AWS S3 bucket service to store photo file](https://github.com/AmiBhadani/Photosite/wiki/Demonstration-of-photosite-application-and-AWS-S3-bucket-service-to-store-photo-file)
    * [Dockerize photosite application](https://github.com/AmiBhadani/Photosite/wiki/Dockerize-Photosite-application)
    * [Demonstration to EC2 instance](https://github.com/AmiBhadani/Photosite/wiki/Demonstration-to-EC2-instance)
* Discussing of anything not working
* [Special issues](https://github.com/AmiBhadani/Photosite/wiki/Special-issues)

1.	Introduction and purpose
a.	Introduction- This is a simple photo sharing application using Ruby on rail. User can view the photo and comment on that photo by clicking on user name. This application is deployed to AWS EC2 instance using docker container.
b.	Using docker it is easy to run your application on any machine which has docker installed.
c.	Youtube link
	

d.	

3.	D
4.	Special issues
a.	question: "what happens when an instance stops running?
Answer: when you stop instance or shut down your data is lost. Solution for this is create image(Amazon machine image -AMI) of that instance at this stage.It will freeze your data and save it to amazon S3 bucket as an AMI. When we run this image it will give us same instance with same configuration and data.


b.	Question: "what happens when you reboot an instance and what can you do?"
Answer: When we reboot an instance or stop instance the public IP assigned to that instance will be changed and this will be big problem when you work in team and you have to give public IP every time after reboot instance or stop instance.
Solution to this problem is that allocate elastic IP to EC2 instance. This will be static IP and remain same so you do not have to change every time after reboot instance.




