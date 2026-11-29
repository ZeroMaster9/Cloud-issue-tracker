# Lab 7 Deployment Record: API Gateway + S3 (Floci)

Fill this in as you go. It is your evidence for the practical.

**Name:** Ahmed Ramy **Student ID:** 217380 **Group:** A1/Ai **Date:** 29 November 2026

## Part 1: Floci and Lab 6

| Check | Result |
|---|---|
| `aws sts get-caller-identity` account | 000000000000 |
| `CloudIssues` table status | ACTIVE |
| `cloud-issue-api` function state | Active |
| Way used (A Floci Dash / B Git Bash) | B Git Bash |

## Part 2: Lambda code and settings

| Key | Value set |
|---|---|
| `DYNAMODB_TABLE` | CloudIssues |
| `CORS_ORIGINS` | http://localhost:4566 |
| `NODE_ENV` | production |

Checked with the other way? (yes/no): yes (aws lambda get-function-configuration --query Environment.Variables showed all three)

## Part 3: API Gateway

| Item | Value |
|---|---|
| API name | cloud-issue-http-api |
| API_ID | e79761ac4e |
| API_URL | http://e79761ac4e.execute-api.localhost.floci.io:4566 |
| Number of routes | 6 |
| Stage | $default (auto-deploy) |
| `add-permission` done | |

| Test | Request | Expected | My result |
|---|---|---|---|
| T1 | GET /api/health | 200, runtime: lambda | Passed: 200, runtime lambda |
| T2 | POST a valid issue | 201 and a new id | Passed: 201 and a new id |
| T3 | POST title "Hi", priority "Critical" | 400 VALIDATION_ERROR | Passed: 400 VALIDATION_ERROR |
| T4 | DELETE /api/issues/ISS-101 | 404 {"message":"Not Found"} from API Gateway | Passed: 404 {"message":"Not Found"} from API Gateway |
| T5 | OPTIONS from http://localhost:4566 | Access-Control-Allow-Origin: http://localhost:4566 | Passed: Access-Control-Allow-Origin: http://localhost:4566 |
| T6 | OPTIONS from http://evil.example | no Access-Control-Allow-Origin | Passed: no Access-Control-Allow-Origin header |

## Part 4: Website on S3

| Item | Value |
|---|---|
| Bucket | cloud-issue-web |
| Files in bucket (`aws s3 ls`) | css/style.css, index.html, js/app.js, js/config.js, package-lock.json |
| Website URL | http://localhost:4566/cloud-issue-web/index.html |
| Header shows | API online: lambda (production) |
| `bash infra/check-lab7.sh` result | 13 passed, 0 failed |

## Part 5: The journey of one POST request (in my own words)

1. The browser first sends an OPTIONS request to ask whether the page may call the API. Express cors() answers yes for http://localhost:4566, so the browser sees OPTIONS 204.
2. The browser sends POST /api/issues with the JSON body to API Gateway.
3. API Gateway finds the route POST /api/issues and calls the Lambda function cloud-issue-api.
4. Express validates the data and the app stores the issue in the DynamoDB table CloudIssues (PutItem).
5. Lambda returns 201 and the new issue as JSON through API Gateway to the browser, and app.js reloads the list.

| Evidence | Seen? |
|---|---|
| Network: OPTIONS 204 then POST 201 | Yes |
| Network: OPTIONS then PATCH 200 | Yes. The logs show PATCH /api/issues/bc0192e8-.../status at 11:08:08 |
| New issue in DynamoDB with status Resolved | Yes. The scan shows ISS-101 and "Checker test issue" both Resolved, plus the open issues |
| Log lines for OPTIONS and POST, plus a REPORT line | Yes. Log lines exist for OPTIONS, POST, GET and PATCH |
| No log line for T4 (DELETE). Why? | API Gateway has no DELETE route, so it answers 404 itself and Lambda is never invoked. Nothing reaches CloudWatch Logs |

## Part 6: Floci vs real AWS

Four things that change on real AWS:

1. The account and keys: my own AWS account and secret access keys instead of account 000000000000 and the keys "test".
2. Permissions: they are always checked, so a missing permission gives AccessDenied. On Floci they are stored but not checked.
3. The API address: a real internet name, https://<id>.execute-api.us-east-1.amazonaws.com, instead of the address I built myself ending in localhost.floci.io:4566.
4. The bucket name and CORS_ORIGINS: the bucket name must be unique in the whole world (cloud-issue-web-<student-id>), and CORS_ORIGINS must be the real website address http://<bucket>.s3-website-us-east-1.amazonaws.com.

One thing that does not change:

Our code. The backend/ and frontend/ files are exactly the same on real AWS.

Why a real website bucket needs a bucket policy, and what it allows:

Real AWS blocks public buckets by default, to stop data being leaked by mistake. To publish a website I must switch off "Block public policy" for this one bucket and add a bucket policy. The policy in infra/s3/public-read-policy.json allows everyone (Principal "*") to read files (s3:GetObject) in this bucket only. Nobody can upload, list or delete. It is the smallest permission that makes the website work.

## Screenshots

- [ ] Floci Dash: API Gateway > cloud-issue-http-api > Routes
- [ ] REST Client: T2 201 and T4 404
- [ ] Floci Dash: S3 > cloud-issue-web
- [ ] Website with "API online: lambda (production)"
- [ ] DevTools Network: OPTIONS 204 then POST 201
- [ ] Floci Dash: CloudWatch Logs > /aws/lambda/cloud-issue-api
