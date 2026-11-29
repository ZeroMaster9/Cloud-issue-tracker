# Lab 7 Deployment Record: API Gateway + S3 (Floci)

Fill this in as you go. It is your evidence for the practical.

**Name:** ____________________ **Student ID:** ____________ **Date:** ____________

## Part 1: Floci and Lab 6

| Check | Result |
|---|---|
| `aws sts get-caller-identity` account | |
| `CloudIssues` table status | |
| `cloud-issue-api` function state | |
| Way used (A Floci Dash / B Git Bash) | |

## Part 2: Lambda code and settings

| Key | Value set |
|---|---|
| `DYNAMODB_TABLE` | |
| `CORS_ORIGINS` | |
| `NODE_ENV` | |

Checked with the other way? (yes/no): ____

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
| Files in bucket (`aws s3 ls`) | |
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
| Network: OPTIONS then PATCH 200 | |
| New issue in DynamoDB with status Resolved | |
| Log lines for OPTIONS and POST, plus a REPORT line | |
| No log line for T4 (DELETE). Why? | |

## Part 6: Floci vs real AWS

Four things that change on real AWS:

1.
2.
3.
4.

One thing that does not change:

Why a real website bucket needs a bucket policy, and what it allows:

## Screenshots

- [ ] Floci Dash: API Gateway > cloud-issue-http-api > Routes
- [ ] REST Client: T2 201 and T4 404
- [ ] Floci Dash: S3 > cloud-issue-web
- [ ] Website with "API online: lambda (production)"
- [ ] DevTools Network: OPTIONS 204 then POST 201
- [ ] Floci Dash: CloudWatch Logs > /aws/lambda/cloud-issue-api
