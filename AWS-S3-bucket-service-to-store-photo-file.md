
All the data used in this application is stored in Sqlite database except photos. Photos are stored in S3 bucket. We can access photos that are stored in s3 bucket using public link in code.
 
**Here are steps to create s3 bucket and use generated link.**
* Create S3 bucket and give name.
   ![create s3 bucket](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/1.2s3.png)

 * Give name.
   ![give name](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/2s3bucket%20name.png)

 * S3 bucket list in AWS console.
   ![bucket list](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/4s3bucketlist.png)

* Upload file on created bucket- once bucket is created, upload photos by clicking on upload file.

   ![upload file](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/5s3upload%20pic.png)
 
   ![add file](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/6s3upload%20pic1.png)

   ![uploaded list](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/7s3uploaded%20pic.png)


* Give permission – under the permission tab of bucket (click on bucket name and it will show tabs) generate policy for bucket. So we can use it public.

 ![permission tab](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/8s3permission%20tab.png)

 ![block access](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/11s3deselectblock%20access.png)

 * Generate bucket policy

 ![edit bucket policy](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/13s3edit%20bucket%20policy.png)

 ![edit policy](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/14s3edit%20policy%20generator.png)

 ![generate policy](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/15s3gen%20policy%201.png)

* Get the public link of an image in s3 bucket- click on image
* Under overview tab copy object URL.

 ![public url of object](https://github.com/AmiBhadani/Photosite/blob/main/screenShots/16s3object%20URL.png)

* Check if link is working fine in new tab of browser.
* Use this link in html.erb file of RoR application.
