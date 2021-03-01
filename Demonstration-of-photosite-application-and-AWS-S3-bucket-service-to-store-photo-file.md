## Demonstration of application working
All the data used in this application is stored in Sqlite database except photos. Photos are stored in S3 bucket. We can access photos that are stored in s3 bucket using public link in code.
## AWS S3 bucket service to store photo files.
Here are steps to create s3 bucket and use generated link.
1* .	Create S3 bucket and give name.
* ![createbucketname]()
* 2.	Upload file on created bucket- once bucket is created, upload photos by clicking on upload file.
* 3.	Give permission – under the permission tab of bucket (click on bucket name and it will show tabs) generate policy for bucket. So we can use it public.
* 4.	Get the public link of an image in s3 bucket- click on image
* Under overview tab copy object URL.
* Check if link is working fine in new tab of browser.
* Use this link in html.erb file of RoR application.
