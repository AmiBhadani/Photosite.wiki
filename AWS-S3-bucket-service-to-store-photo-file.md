
All the data used in this application is stored in Sqlite database except photos. Photos are stored in S3 bucket. We can access photos that are stored in s3 bucket using public link in code.
 
**Here are steps to create s3 bucket and use generated link.**
* Create S3 bucket and give name.
![create s3 bucket](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/1.1S3.png)

give name
* Upload file on created bucket- once bucket is created, upload photos by clicking on upload file.
* Give permission – under the permission tab of bucket (click on bucket name and it will show tabs) generate policy for bucket. So we can use it public.
* Get the public link of an image in s3 bucket- click on image
* Under overview tab copy object URL.
* Check if link is working fine in new tab of browser.
* Use this link in html.erb file of RoR application.
