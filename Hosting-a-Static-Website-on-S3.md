## Step 1: Creating an S3 Bucket
- First, navigate to the **S3** service on AWS.
- Click on **Create bucket**, enter a unique name, and select the region.
- Ensure you uncheck **Block all public access** to make the website viewable by anyone.
- Click **Create bucket**.
![]("C:\Users\Zeel\OneDrive\Pictures\Screenshots\Screenshot 2024-10-07 212026.png")

## Step 2: Enabling Static Website Hosting
- After creating the bucket, go to the **Properties** tab and scroll down to **Static website hosting**.
- Enable static website hosting and set `index.html` as the homepage.
- AWS will generate a **website endpoint URL** where your site will be hosted.

## Step 3: Uploading Website Files
- In the **Objects** tab of your S3 bucket, click on **Upload**.
- Upload your **HTML**, **CSS**, and **JavaScript** files.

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

```markdown
## Step 5: Testing the Website
- After the files are uploaded and made public, visit the **website endpoint URL** to test the website.



