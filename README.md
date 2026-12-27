# AWS S3 Static Website Lab

I built and hosted my own portfolio page on Amazon S3, secured the account first, then broke the site on purpose twice and fixed it both times.

**Live site:** http://johnathanblair-portfolio-2026.s3-website.us-east-2.amazonaws.com

## What I did

1. **Secured the account** — MFA (TOTP) registered on my AWS Builder ID before touching anything else.
2. **Budget alert** — zero-spend budget in AWS Budgets, so I get an email the moment anything costs money.
3. **IAM admin user** — created a named IAM user with AdministratorAccess for daily work instead of using root. On the AWS free plan, IAM console sign-in is gated, so Builder ID MFA remains the account protection — knowing where the plan walls are is part of the lab.
4. **S3 bucket** — created `johnathanblair-portfolio-2026` (us-east-2), unblocked public access for this bucket only, uploaded `index.html` and `error.html`.
5. **Static website hosting** — enabled hosting with index/error documents and a bucket policy allowing only `s3:GetObject` on the bucket contents.
6. **Break it, fix it**
   - Ticket 1: deleted the bucket policy → **403 Forbidden (AccessDenied)** → restored the policy → site back.
   - Ticket 2: renamed `index.html` to `home.html` → **PAGE NOT FOUND** error document served → renamed it back → site back.
7. **Kept it live** — upgraded the page to a styled portfolio card. It stays up free, watched by the zero-spend budget.

## Tools

Amazon S3, IAM, AWS Budgets, bucket policies, HTML/CSS.

## Screenshots

| Step | Screenshot |
| --- | --- |
| MFA registered | `screenshots/01-root-mfa.png` |
| Zero-spend budget | `screenshots/02-budget-alert.png` |
| IAM admin user | `screenshots/03-admin-user.png` |
| Bucket with files | `screenshots/03-bucket-files.png` |
| Site live (first version) | `screenshots/04-site-live.png` |
| Break and fix (403 + error page) | `screenshots/05-break-and-fix.png` |
| Final styled site | `screenshots/06-site-final.png` |

All screenshots are cleaned before publishing: account IDs, emails, and browser bookmarks removed.

## Bucket policy used

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::johnathanblair-portfolio-2026/*"
    }
  ]
}
```
