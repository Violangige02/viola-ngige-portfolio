# Viola Ngige — Portfolio Website

## Project Overview
Personal portfolio website hosted on AWS S3 with CloudFront CDN delivery.

## Live Site
- S3 URL: http://viola-ngonyo-ngige-portfolio.s3-website-us-east-1.amazonaws.com
- CloudFront URL: Coming soon — pending account verification

## Services Used
- Amazon S3 — object storage and static website hosting
- CloudFront — global CDN (pending)
- S3 Bucket Policy — public read access

## Key Concepts Learned

**S3 (Simple Storage Service)** — AWS object storage. Files are stored as 
objects in buckets. Used for static website hosting by enabling the feature 
and pointing to index.html.

**Bucket Policy** — JSON-based permissions that control who can access your 
S3 objects. We used Principal * with s3:GetObject to allow public read access.

**CloudFront** — AWS Content Delivery Network. Caches your website at edge 
locations globally so users get fast load times from the nearest server. 
Also provides HTTPS.

**Static Website Hosting** — S3 can serve HTML files directly as a website 
without needing a web server like Apache or Nginx.

## Architecture
```
User → CloudFront Edge Location → S3 Bucket → index.html
```

## Screenshots

### S3 Bucket Created
![Create Bucket](screenshots/Create_bucket.png)

### index.html Uploaded to S3
![Upload Website](screenshots/upload_my_website.png)

### Upload Successful
![Upload Success](screenshots/upload-website.png)

### Bucket Policy Configured
![Bucket Policy](screenshots/give-permission-using-bucket-policy.png)

### CloudFront Error — Account Verification Required
![CloudFront Error](screenshots/error-while-configuring-cloudfront.png)

### HTTPS — pending CloudFront
![CloudFront Error](screenshots/static-website.png)


## Issue Log
- CloudFront distribution blocked pending AWS account verification
- Workaround: S3 static website URL used temporarily
- Resolution: Awaiting AWS Support response

## Project Status
- [x] S3 bucket created
- [x] index.html uploaded  
- [x] Static website hosting enabled
- [x] Bucket policy configured
- [ ] CloudFront distribution — pending account verification
- [ ] HTTPS — pending CloudFront
- [ ] Custom domain — future enhancement
