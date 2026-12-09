# Secure, monitored static website on AWS

My first hands-on AWS project. I built it while studying for the AWS Certified Cloud Practitioner exam, to practise hosting, securing and monitoring something real rather than only reading about it.

![Working site](screenshots/site-working.png)

## What it is

A one-page website hosted on AWS. The page itself is simple. The point of the project is how it is hosted:

- **Amazon S3** stores the page in a private bucket.
- **Amazon CloudFront** serves it to visitors over HTTPS.
- **Amazon CloudWatch** watches for errors and emails me through **Amazon SNS** if something goes wrong.
- **AWS Budgets** alerts me if spending ever goes above my limit.

## Architecture

![Architecture diagram](screenshots/architecture.png)

Visitor, then CloudFront, then the private S3 bucket. CloudWatch watches CloudFront and sends an email alert through SNS.

## Security decisions

- **Root account protected with MFA** and not used for day-to-day work. I created a separate IAM user, also with MFA.
- **S3 bucket is private.** Block all public access is switched on. Opening the bucket's direct link gives "Access denied", which is what I want.
- **Only CloudFront can read the bucket.** I used Origin Access Control and a bucket policy that allows CloudFront for this one distribution.
- **HTTPS only for visitors**, handled by CloudFront.

![Block public access](screenshots/block-public-access.png)
![Direct link is denied](screenshots/direct-link-denied.png)

Note: I gave my IAM user AdministratorAccess because this is a personal learning account. In a real team I would give people only the permissions they need (least privilege).

## Monitoring

- A CloudWatch alarm watches the CloudFront `4xxErrorRate` metric. It goes into alarm if more than 5% of requests return a 4xx error over 5 minutes.
- I chose 5% because it ignores the odd mistyped address but catches a real fault such as a missing file or a permissions problem.
- Missing data is treated as "good", because a quiet site sends little data and would otherwise sit on "Insufficient data".
- The alarm emails me through an SNS topic. I tested it by requesting made-up pages on the site.

![Alarm details](screenshots/alarm-details.png)
![CloudFront monitoring](screenshots/cloudfront-monitoring.png)
![Confirmed subscription](screenshots/sns-confirmed.png)

## Problems I solved

1. **"Access denied" on the main address.** The site loaded at `/index.html` but not at the bare address. I tested both to narrow it down. The bucket and permissions were fine, so the missing piece was the **default root object**. Setting it to `index.html` in CloudFront fixed it.
2. **Alarm stuck on OK however many errors I sent.** When I checked the alarm details, it was watching the wrong metric: an SNS metric (`NumberOfNotificationsDelivered`) instead of the CloudFront error rate. I edited the alarm to use `AWS/CloudFront` `4xxErrorRate`, and changed the missing-data setting so it behaved properly on a low-traffic site.
3. **CloudFront metrics in a different region.** CloudFront reports its metrics in US East (N. Virginia), so the alarm and its SNS topic had to be created there, not in London.

## What I learned

- How a private S3 bucket and CloudFront work together, and why that is safer than making a bucket public.
- Reading alarm details carefully, instead of assuming a setting is right because it saved.
- Working out what is wrong by testing one thing at a time.

## What I would do next

- Rebuild the whole thing with **Terraform**, so it can be recreated from code instead of clicking in the console.
- Add a **GitHub Actions** pipeline that deploys changes to the site automatically.
- Add a custom error page and the managed security headers policy in CloudFront.
- Replace AdministratorAccess with a narrower IAM policy.

## Cost

Built on a new AWS account's free credits, with a budget alert set up first. [Delete this line if it isn't true for your account.]
