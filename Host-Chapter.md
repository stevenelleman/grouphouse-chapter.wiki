1. Set up S3 bucket, name it the intended domain name for the location (e.g. oakland.grouphouse.io).  
2. Create policy:
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::oakland.grouphouse.io"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::oakland.grouphouse.io/*"
        }
    ]
}
```
3. Create new user and apply policy. Generate key pair for AWS CLI usage. 
4. Set up Cloudfront Distribution, using the S3 bucket as the origin. 
5. Make TLS cert for domain name. 
6. Point Cloudfront Distribution at S3 bucket, attach TLS cert to Distribution. 
7. Send the Distribution Domain Name (e.g. `${random string}.cloudfront.net`) to stevenelleman to add as an A Record of `grouphouse.io` Hosted Zone. 
8. Make Github Action for re-building changes, pushing changes to S3 bucket, which will require AWS CLI key pair. 