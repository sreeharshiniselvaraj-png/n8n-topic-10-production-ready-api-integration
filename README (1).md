# Topic 10: Building Production-Ready API Integration Projects

## Overview

This project demonstrates how to prepare and monitor an API integration
workflow in n8n. It covers environment configuration, webhook
authentication, scheduled API health checks, error handling, downtime
alerts, and workflow export.

## Workflow

The main workflow is named **N8N Production Uptime Monitor**.

### Main flow

1.  Schedule Trigger starts the workflow every 5 minutes.
2.  `Ping API Endpoint` sends a GET request to
    `{{ $env.API_BASE_URL }}/users/2`.
3.  The If node checks whether the response status code is 200.
4.  If the API is healthy, the workflow follows the `API Healthy` No
    Operation branch.
5.  If the request fails or the status is not 200, the workflow sends a
    downtime alert to Postman Echo.
6.  The alert includes the alert name, endpoint, status code, error
    message, and timestamp.

A separate existing workflow, **N8N Lead Webhook Workflow**, was used to
demonstrate Header Auth protection for a production webhook.

## Security

-   The lead webhook uses an n8n Header Auth credential.
-   The webhook request was tested with and without the configured
    header.
-   The uptime workflow uses an environment-variable expression for its
    API base URL.
-   Environment-variable access inside nodes is restricted by the hosted
    n8n instance setting `N8N_BLOCK_ENV_ACCESS_IN_NODE`. The
    administrator must review this setting before the
    environment-variable test can pass.
-   Do not commit credential values, API keys, or webhook secrets to
    this repository.

## Test summary

  Test                                  Result
  ------------------------------------- ----------------------
  TC-001 Environment variable parsing   Blocked
  TC-002 Node version upgrade           Not verified
  TC-003 Production webhook security    Pass with limitation
  TC-004 Scheduled health check         Partial
  TC-005 Downtime alert                 Partial
  TC-006 Export workflow JSON           Pass

See [TEST_PLAN_AND_RESULTS.md](TEST_PLAN_AND_RESULTS.md) for details.

## Known limitations

-   The hosted n8n instance denied environment-variable access inside
    the node.
-   The ReqRes request returned HTTP 401 because the endpoint request
    did not have the required API authentication.
-   The downtime alert was delivered successfully, but the test did not
    produce the expected HTTP 404 response.
-   The workflow was configured for a 5-minute schedule. The test plan's
    1-minute cadence and less-than-1-second offset were not verified.
-   No outdated node version was confirmed, so no node upgrade or
    deprecated JSON-key migration was demonstrated.

## Files

-   `README.md` --- project overview and workflow summary
-   `REQUIREMENT.md` --- project objective, scope, and requirements
-   `IMPLEMENTATION.md` --- workflow configuration and implementation
    notes
-   `TEST_PLAN_AND_RESULTS.md` --- test cases and observed results

## Importing the workflow

The n8n workflow JSON was exported from the n8n editor. Import the
exported JSON into an n8n instance and review credentials, environment
variables, and endpoint access before activating it. The JSON export is
a separate file and should be added to this repository only after
checking that it contains no secrets.
