# Lab 8 Results: Scale and Secure

Student name: Ahmed Ramy   Student ID: 217380

Date: 29 November 2026

## Part 2: Resources created

Paste the output of `bash infra/check-lab8.sh` (the first block, "Floci and the 10 services"):

```
== Floci and the 10 services ==
  PASS  Floci answers on :4566
  PASS  DynamoDB table SocialPosts exists
  PASS  DynamoDB table SocialComments exists
  PASS  DynamoDB table SocialUsers exists
  PASS  DynamoDB table SocialSessions exists
  PASS  DynamoDB table SocialNotifications exists
  PASS  S3 bucket has index.html
  PASS  SQS queue social-write-events-queue
  PASS  SNS topic social-notifications-topic
  PASS  EventBridge rule social-audit-rule
  PASS  Secret social-app/config
  PASS  IAM role has a policy with no Resource "*"
  PASS  Log group /aws/ecs/social-backend
  PASS  Load balancer target group social-tg
  PASS  ECS cluster social-cluster
```

All ten services built by `bash infra/run-floci.sh`. The five DynamoDB tables and the
three frontend objects were also confirmed directly with `awsl dynamodb list-tables` and
`awsl s3 ls s3://social-frontend-bucket`.

## Parts 4 and 5: k6 results

Run `bash infra/reset-data.sh` before each run so both runs start from the same data.

| Value from the k6 summary            | Run A: 1 worker (vertical) | Run B: 3 workers (horizontal) |
|--------------------------------------|----------------------------|-------------------------------|
| http_req_duration p(95)              | 11.91 ms                   | 11.45 ms                      |
| http_req_failed (rate)               | 0.00 %                     | 0.00 %                        |
| http_reqs (requests per second)      | 6683 total, 41.58 /s       | 6725 total, 41.81 /s          |
| Workers seen (served_by_* lines)     | served_by_ecs_task_vertical: 6682    | served_by_ecs_task_1: 2241, _2: 2241, _3: 2242 |
| rate_limited_429                     | 0                          | 0                             |
| Thresholds passed? (yes/no)          | yes                        | yes                           |

In 3 to 5 sentences: did 3 workers beat 1 worker? Why or why not on one laptop?

> Three workers did not meaningfully beat one worker. p(95) went from 11.91 ms to 11.45 ms
> and throughput from 41.6 to 41.8 requests per second, which is noise rather than a win.
> The reason is that all three Node processes and Floci itself share the single CPU of this
> laptop, so the work is not actually being done in parallel the way it would be on three
> separate machines. What did change is the distribution: the 6724 requests were split
> almost exactly in thirds across the three workers (2241 / 2241 / 2242), which proves the
> load balancer's round-robin is working. On real AWS each task would get its own vCPU and
> the three copies would genuinely serve three times the load.

## Part 5: Failover drill (Run C)

- Time (in seconds after start) when you ran `./infra/scale-test.sh kill 2`: early in the
  run rather than at the 30-second mark, worker 2 had served 18 requests when it died
- http_req_failed at the end: 0.01 % (1 failed request out of 6636)
- Workers seen after the kill (from the instance badge or curl): ecs-task-1 and ecs-task-3
  only, the six-request loop returned 1, 1, 1, 3, 3, 1
- The line in `infra/.run/logs/lb.log` that shows the failure:

```
[lb] upstream http://localhost:3002/ failed:
```

The message after the colon is empty because Node raises an AggregateError when it cannot
reach the port, and that error carries no message text. The failure itself is confirmed by
the line and by the fact that only workers 1 and 3 answered afterwards.

served_by totals for the whole run: served_by_ecs_task_1 3307, served_by_ecs_task_2 18, served_by_ecs_task_3 3309,
p(95) 28.22 ms. The single failed request is the one that was already in flight to worker 2
at the moment it was killed; after that the load balancer stopped sending to it.

## Part 6: Security checks

| Test | What you saw | Pass? |
|------|--------------|-------|
| S1 security headers | `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:` | yes |
| S2 80 requests, how many 429 | 59 × 200, 21 × 429 | yes |
| S3 fake X-Forwarded-For, still 429? | yes, 429 (the worker ignores the header unless TRUST_PROXY=1, which only the horizontal workers set behind our own LB) | yes |
| S4 600-character post | 400, `content exceeds 500 characters` | yes |
| S5 `<script>` post | 201, saved content is just `hi`, the script block was stripped by the sanitiser | yes |
| S6 audit log lines (AUDIT and SECURITY_ALERT) | `AUDIT POST_CREATED {"postId":"f9f63d91-...","author":"me",...}` and repeated `SECURITY_ALERT {"type":"RATE_LIMIT_EXCEEDED","ip":"::1","path":"/posts",...}` | yes |
| S7 messages waiting in SQS | `ApproximateNumberOfMessages: 3952`, and `PostLiked` / `CommentAdded` bodies readable with receive-message | yes |

Final automatic check, one worker with the normal rate limit: `Result: 22 passed, 0 failed`.

## Reflection

1. Trace one Like through the architecture in your own words (browser to the database and the events).

> The browser sends `POST /api/posts/<id>/like` to the load balancer on :8080. The load
> balancer picks the next healthy worker in round-robin and forwards the request to port
> 3001, 3002 or 3003. That worker authenticates the session token by reading the
> SocialSessions table, then updates DynamoDB with an `ADD likes :one` atomic counter on the
> SocialPosts item, so two simultaneous likes cannot overwrite each other. It then sends a
> message to the SQS queue `social-write-events-queue`, publishes a `PostLiked` event on the
> EventBridge bus, and publishes a notification to the SNS topic, which pushes it to the
> app's own `/internal/sns-notify` endpoint. The `social-audit-rule` copies every event into
> CloudWatch Logs as the audit trail, and the response goes back the same way it came.

2. Why must the workers be stateless? Name one thing in this app that would break if sessions were kept in memory.

> Any worker has to be able to answer any request, because the load balancer sends requests
> to whichever worker is next and the set of workers changes when one crashes or a new one
> starts. Login sessions are the thing that would break: they are stored in the
> SocialSessions DynamoDB table precisely so that logging in through worker 1 still works on
> workers 2 and 3. If sessions lived in each worker's memory, a user logged in on worker 1
> would be treated as anonymous by workers 2 and 3, and every failover would log everyone
> out. The in-memory rate limiter is the one deliberate exception, which is why each worker
> counts separately in horizontal mode.

3. Name two things that are only recorded on Floci but really act on real AWS.

> The ECS service and Application Auto Scaling: on Floci the task definition, desired count
> and scaling policy are only recorded, and the actual workers are ordinary Node processes
> started by `scale-test.sh`. And the Application Load Balancer: `social-alb` and the target
> group `social-tg` are recorded, while the real traffic in this lab goes through the small
> Node.js round-robin proxy that `scale-test.sh` starts on port 8080.
