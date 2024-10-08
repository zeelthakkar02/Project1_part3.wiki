
## Step 1: Creating an S3 Bucket
- First, navigate to the **S3** service on AWS.
- Click on **Create bucket**, enter a unique name, and select the region.
- Ensure you uncheck **Block all public access** to make the website viewable by anyone.
- Click **Create bucket**.
![Bucket Creation Screen](https://github.com/zeelthakkar02/Project1_part3/blob/82aaf8c7efdf6f15a0032dad30a00f712d2efa5b/create%20bucket)


## Step 2: Enabling Static Website Hosting
- After creating the bucket, go to the **Properties** tab and scroll down to **Static website hosting**.
- Enable static website hosting and set `index.html` as the homepage.
- AWS will generate a **website endpoint URL** where your site will be hosted.
![Static Website Hosting Settings](https://github.com/zeelthakkar02/Project1_part3/blob/82aaf8c7efdf6f15a0032dad30a00f712d2efa5b/enabaling)


## Step 3: Uploading Website Files
- In the **Objects** tab of your S3 bucket, click on **Upload**.
- Upload your **HTML**, **CSS**, and **JavaScript** files.
![Uploading Files](https://github.com/zeelthakkar02/Project1_part3/blob/82aaf8c7efdf6f15a0032dad30a00f712d2efa5b/uploading%20files)


## Step 4: Setting Permissions
- Make the files public by selecting them, clicking **Actions**, and choosing **Make public**.
- Alternatively, use a **Bucket policy** to automatically allow public access for all files in the bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::websysgroup7/*"
    }
  ]
}
(path/to/your-image.png
```
![bucket policy](https://github.com/zeelthakkar02/Project1_part3/blob/82aaf8c7efdf6f15a0032dad30a00f712d2efa5b/bucket%20policy)
![Website Running](https://github.com/zeelthakkar02/Project1_part3/blob/82aaf8c7efdf6f15a0032dad30a00f712d2efa5b/static%20website%20hosting)



## Step 5: Testing the Website
- After the files are uploaded and made public, visit the **website endpoint URL** to test the website.
<img width="955" alt="Screenshot 2024-10-08 000057" src="https://github.com/user-attachments/assets/1901787b-363e-496c-8f56-7fb7f5a19f90">



