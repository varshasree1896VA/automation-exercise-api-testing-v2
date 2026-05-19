# Automation Exercise — API Testing Project-V2

A hands-on API test automation project built using Postman and Newman, testing the public [Automation Exercise](https://automationexercise.com) API. Built to learn real-world QA automation practices — collection design, environment management, chained CRUD flows, CLI execution, and report generation.

\---

## What I Built

|Metric|Value|
|-|-|
|Total Requests|12|
|Total Assertions|99|
|Pass Rate|100%|
|Average Response Time|222ms|
|Total Run Duration|3.7s|
|Flows Covered|Authentication · User · Product|

\---

## Bug Found — API Contract Deviation

While inspecting response headers in Chrome DevTools, I noticed every endpoint declares `Content-Type: text/html` in the header but delivers JSON in the body. The header is lying about what it is sending.

|Endpoint|Header Claims|Body Actually Delivers|
|-|-|-|
|`POST /api/verifyLogin`|`text/html; charset=utf-8`|JSON|
|`GET /api/productsList`|`text/html; charset=utf-8`|JSON|

**Why it matters:** Postman and Newman passed all 99 assertions because they parse the body directly. But any frontend framework or mobile HTTP client that relies on the Content-Type header to parse responses would fail silently in production.

> Functional tests passed. Contract was broken. Only visible through manual header inspection.

\---

## What Went Wrong \& How I Fixed It

First Newman run — 88 assertions, 1 failure:

```
AssertionError: Company updated successfully
expected '' to deeply equal 'QA Automation Company'
inside "User Flow / get user details by email"
```

**Root cause:** I was validating the updated company value against the `PUT` response instead of the following `GET` request. Classic wrong-response validation in a chained flow.

**Fix:** Traced the full CRUD chain (`Register → Get → Update → Get Again → Delete`), moved the assertion to the correct `GET` request, and used environment variables to properly share data across requests.

**Result:** 99 assertions, 0 failures.

\---

## What I Learned

* A 100% passing test suite can completely miss a real bug — contract compliance needs header-level inspection, not just body validation
* Newman CLI is the real test : Postman UI can hide automation failures that only surface when you run the collection end to end
* CRUD flows must be designed as a chain : validating in the wrong request silently breaks everything downstream
* No Swagger or docs were available : I discovered the full API contract by inspecting Chrome DevTools network tab alone

\---

## Folder Structure

```
automation\_exercise-api-project-v2/
├── collections/          → Postman collection file
├── enviroments/          → API environment variables
├── newman/               → Newman CLI runner config
├── docs-reports/         → HTML test report
├── screenshorts/         → Chrome DevTools \& Newman evidence
└── README.md
```

\---

## Tools Used

Postman · Newman · JavaScript · Chrome DevTools · REST APIs

\---

*Learning project using the public Automation Exercise API. No real user data was used.*

