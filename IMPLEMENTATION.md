# Implementation Document: Topic 10 --- Building Production-Ready API Integration Projects

## 1. Environment configuration

An Edit Fields node named `Load Config` was created to read: -
`{{ $env.API_BASE_URL }}` - `{{ $env.NODE_ENV }}`

The hosted n8n instance returned an environment-variable access-denied
error. The error identified the instance setting
`N8N_BLOCK_ENV_ACCESS_IN_NODE`. Therefore, environment-variable parsing
could not be verified from the node. This requires review by the n8n
administrator; it was not bypassed.

## 2. Node version review

The existing `N8N Performance Tuning Workflow` was inspected for an
outdated-node warning. No outdated node warning was found during the
review. No node upgrade or deprecated JSON-key migration was performed
or claimed.

## 3. Production webhook security

The existing workflow `N8N Lead Webhook Workflow` was configured with: -
HTTP method: POST - Path: `receive-leads-topic7` - Authentication:
Header Auth - Response mode: Respond Immediately

The production webhook was tested using Postman: - A request without the
configured authentication header was rejected with an authorization
error. - A request with the configured header was accepted and returned
`Workflow was started`.

The observed result demonstrates Header Auth credential checking. It
does not demonstrate cryptographic HMAC signature verification.

## 4. Uptime monitoring workflow

The workflow was named `N8N Production Uptime Monitor`.

### Nodes and connections

1.  `Schedule Trigger` --- configured to run every 5 minutes.
2.  `Ping API Endpoint` --- HTTP Request GET to
    `{{ $env.API_BASE_URL }}/users/2`.
3.  `If` --- checks whether `{{ $json.statusCode }}` equals `200`.
4.  `API Healthy` --- No Operation node on the True branch.
5.  `Send Downtime Alert` --- HTTP Request POST to
    `https://postman-echo.com/post`.

### Error handling

The error output from `Ping API Endpoint` is connected to
`Send Downtime Alert`. The If node's False branch is also connected to
the alert node.

### Alert body

The alert body is configured as JSON and contains: - `alert`:
`CRITICAL DOWNTIME DETECTED` - `endpoint`: `ReqRes API` - `statusCode`:
error status - `errorMessage`: error message - `timestamp`: error
timestamp

### Observed execution

The API request returned HTTP 401 with a missing API key message. The
error branch handled the failure and sent the alert to Postman Echo. The
echo response showed the alert data, including status code 401, the
error message, and timestamp.

The overall workflow execution completed because the error was handled
and the alert request succeeded. This does not mean the monitored API
returned HTTP 200 or was healthy.

## 5. Save, activate, and export

The workflow was: - Renamed to `N8N Production Uptime Monitor`. -
Saved. - Exported as JSON. - Activated.

Before importing or activating the export in another environment, review
credentials, environment-variable availability, and endpoint
authentication. Do not publish secrets in the repository.
