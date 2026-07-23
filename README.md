# AWS Notes

A public notebook documenting my journey through AWS — services, concepts, best practices, and lessons learned from real projects.

---

## Core Services Learned

### Amazon S3 (Simple Storage Service)
- Object storage for files, images, and static websites
- Bucket policies control public/private access
- Static website hosting available with a single toggle
- Storage classes optimize cost based on access frequency

**Used in:** [QR Code Generator](https://github.com/ahmadwaheed1290/qr-code-generator-aws) | [Static Portfolio](https://github.com/ahmadwaheed1290)

---

### AWS Lambda
- Serverless compute — code runs only when triggered
- No servers to manage, no idle costs
- Supports Python, Node.js, Java, and more
- Best for event-driven and short-lived workloads

**Used in:** [AI Image Analyzer](https://github.com/ahmadwaheed1290/ai-image-analyzer-aws) | [Contact Form](https://github.com/ahmadwaheed1290/serverless-contact-form-aws) | [Notification Scheduler](https://github.com/ahmadwaheed1290/smart-notification-scheduler-aws) | [QR Generator](https://github.com/ahmadwaheed1290/qr-code-generator-aws) | [Weather Dashboard](https://github.com/ahmadwaheed1290/weather-dashboard-aws)

---

### Amazon API Gateway
- Managed service for creating REST and HTTP APIs
- Routes incoming requests to Lambda functions
- Built-in CORS, throttling, and authentication
- Pay per API call

**Used in:** All Lambda-based projects

---

### Amazon DynamoDB
- Fully managed NoSQL database
- Single-digit millisecond latency
- Serverless — scales automatically
- Best for key-value and document data

**Used in:** [Notification Scheduler](https://github.com/ahmadwaheed1290/smart-notification-scheduler-aws)

---

### Amazon CloudFront
- Global content delivery network (CDN)
- Serves content from the edge location closest to the user
- Reduces latency and improves load times
- Adds HTTPS to any S3-hosted site

**Used in:** Portfolio deployment — [Live](https://d2uko7csallknv.cloudfront.net)

---

### Amazon SES (Simple Email Service)
- Managed email sending service
- Pay per email — free tier covers 1000 emails per month
- Sandbox mode restricts to verified addresses initially

**Used in:** [Contact Form](https://github.com/ahmadwaheed1290/serverless-contact-form-aws) | [Notification Scheduler](https://github.com/ahmadwaheed1290/smart-notification-scheduler-aws)

---

### EventBridge Scheduler
- Time-based trigger for AWS services
- Can trigger Lambda at exact future dates and times
- Supports recurring schedules (cron expressions)
- Self-deleting schedules save on cleanup

**Used in:** [Notification Scheduler](https://github.com/ahmadwaheed1290/smart-notification-scheduler-aws)

---

### Amazon Rekognition
- AI-powered image and video analysis
- Detects objects, scenes, faces, text
- Pre-trained model — no ML expertise needed
- Free tier covers 5000 images per month

**Used in:** [AI Image Analyzer](https://github.com/ahmadwaheed1290/ai-image-analyzer-aws)

---

## Key Concepts

### Serverless Architecture
Applications built without managing servers. Services scale automatically and you pay only for what you use.

### IAM (Identity and Access Management)
Controls who can do what within your AWS account. Every service needs proper permissions to work.

### CORS (Cross-Origin Resource Sharing)
Browser security mechanism that controls which domains can call an API. Must be configured on API Gateway.

### Regions and Availability Zones
- Regions are geographic locations (e.g. ap-southeast-1 = Singapore)
- Each region has multiple isolated data centers (AZs)
- Choose region closest to your users for lower latency

---

## Common Commands I Use

### AWS CLI — S3

```bash
# List all buckets
aws s3 ls

# Upload a file to bucket
aws s3 cp index.html s3://ahmadwaheed-portfolio/

# Sync entire folder to S3
aws s3 sync ./website s3://ahmadwaheed-portfolio/

# Download from S3
aws s3 cp s3://bucket-name/file.txt ./
```

### AWS CLI — Lambda

```bash
# List all Lambda functions
aws lambda list-functions

# Deploy new code to Lambda
aws lambda update-function-code \
  --function-name my-function \
  --zip-file fileb://function.zip

# Invoke Lambda function
aws lambda invoke \
  --function-name my-function \
  --payload '{"key":"value"}' response.json
```

### AWS CLI — CloudFront

```bash
# List all distributions
aws cloudfront list-distributions

# Create cache invalidation
aws cloudfront create-invalidation \
  --distribution-id E3TL3HQEVWTUKN \
  --paths "/*"
```

### AWS CLI — DynamoDB

```bash
# List tables
aws dynamodb list-tables

# Put item
aws dynamodb put-item \
  --table-name notifications \
  --item '{"id":{"S":"123"},"message":{"S":"Hello"}}'

# Scan table
aws dynamodb scan --table-name notifications
```

---

## Lessons Learned

- Always deploy code to test — local success does not guarantee cloud success
- CORS errors are the most common blocker for API calls from browsers — configure it on API Gateway from the start
- Time zones matter — AWS defaults to UTC, always convert to local time in code
- Free tier is generous — most learning projects cost zero when set up correctly
- Documentation is your best friend when a service is new
- Bucket names must be globally unique across all of AWS
- IAM permissions are the number one source of "why is this not working" moments
- Cache invalidation is critical after deploying to CloudFront — updates are not instant
- Always test Lambda functions with the built-in test tool before wiring up the API

---

## Best Practices

- Use IAM roles instead of hardcoded credentials
- Enable HTTPS via CloudFront for any public site
- Set up billing alerts to avoid surprise bills
- Version control your infrastructure code
- Test Lambda functions with the built-in test tool before integrating
- Never commit AWS access keys to public repositories
- Use environment variables for API keys and secrets
- Enable versioning on S3 buckets that hold important data

---

## Currently Learning

## GitHub Actions for AWS Deployments

Automated CI/CD workflows that deploy directly to AWS resources.

### Common Pattern for EC2 Deployment

- Store SSH key and server details as encrypted repository secrets
- Use `appleboy/ssh-action` for SSH-based deployments
- Trigger on push to `main` branch
- Run docker commands remotely on the target server

### Key Lessons

- Never commit `.pem` files or credentials to the repository
- Use `${{ secrets.SECRET_NAME }}` syntax in workflow files
- Test workflows with a dummy commit before relying on them for production
- Set up branch protection to prevent accidental pushes to main

**Used in:** [Task Manager DevOps](https://github.com/ahmadwaheed1290/task-manager-devops)

---

## Author
Ahmad Waheed — [LinkedIn](https://www.linkedin.com/in/ahmadwaheed2002/)
Portfolio: [d2uko7csallknv.cloudfront.net](https://d2uko7csallknv.cloudfront.net)
