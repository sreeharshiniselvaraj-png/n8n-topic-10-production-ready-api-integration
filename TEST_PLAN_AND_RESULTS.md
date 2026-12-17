# Test Plan and Results: Topic 10 --- Building Production-Ready API Integration Projects

## 1. Test summary

  -------------------------------------------------------------------------------------------------------
  Test ID        Test case              Expected result   Observed result                  Status
  -------------- ---------------------- ----------------- -------------------------------- --------------
  TC-001         Environment-variable   Environment       Node returned an access-denied   BLOCKED
                 parsing                values are read   error for environment variables. 
                                        successfully by   The instance setting             
                                        the workflow      `N8N_BLOCK_ENV_ACCESS_IN_NODE`   
                                        node.             restricts access.                

  TC-002         Upgrade outdated node  Outdated nodes    The inspected workflow did not   NOT VERIFIED
                 versions               are identified    show an outdated-node warning.   
                                        and updated;      No upgrade or migration was      
                                        deprecated JSON   demonstrated.                    
                                        keys are migrated                                  
                                        where present.                                     

  TC-003         Production webhook     Unauthorized      Request without the configured   PASS WITH
                 security               request is        header was rejected with an      LIMITATION
                                        rejected;         authorization error. Request     
                                        authorized        with the configured Header Auth  
                                        request is        value returned                   
                                        accepted and      `Workflow was started`. A        
                                        logged/started.   numeric HTTP status for the      
                                                          unauthorized response was not    
                                                          recorded.                        

  TC-004         Scheduled trigger      Trigger runs      The implementation workflow was  PARTIAL
                 cadence                every 1 minute,   configured for every 5 minutes.  
                                        with              A 1-minute cadence and           
                                        approximately     less-than-1-second offset were   
                                        60-second         not measured.                    
                                        intervals and                                      
                                        less than                                          
                                        1-second offset.                                   

  TC-005         Downtime alert         Invalid endpoint  The request returned HTTP 401    PARTIAL
                                        produces HTTP 404 due to the API provider's        
                                        and alert payload missing-API-key requirement. The 
                                        includes status   alert reached Postman Echo and   
                                        404 and           included status 401, error       
                                        timestamp.        message, and timestamp. Expected 
                                                          404 was not verified.            

  TC-006         Export workflow JSON   Workflow JSON is  Workflow JSON export was         PASS
                                        exported          downloaded.                      
                                        successfully.                                      
  -------------------------------------------------------------------------------------------------------

## 2. Test observations

### TC-001 --- Environment-variable parsing

The node attempted to read `API_BASE_URL` and `NODE_ENV` using n8n
environment expressions. The hosted instance denied access and
referenced `N8N_BLOCK_ENV_ACCESS_IN_NODE`. The test is blocked by
instance configuration.

### TC-003 --- Production webhook security

The webhook used Header Auth. The unauthorized request was rejected with
an authorization error. The authorized request started the workflow
successfully. This verifies Header Auth behavior, not cryptographic HMAC
signature validation.

### TC-004 --- Scheduled trigger cadence

The configured implementation interval was 5 minutes, as specified in
the implementation requirement. The separate test-plan requirement of a
1-minute interval and a measured offset below 1 second remains
unverified.

### TC-005 --- Downtime alert

The health-check request returned 401 rather than the expected 404. The
error-handling branch sent an alert to Postman Echo. The received alert
included: - Alert: `CRITICAL DOWNTIME DETECTED` - Endpoint:
`ReqRes API` - Status code: `401` - Error message describing the missing
API key - Timestamp

The alert delivery and payload were demonstrated, but the expected 404
condition was not.

## 3. Overall result

The workflow setup, Header Auth demonstration, alert delivery, save,
activation, and JSON export were completed. Topic 10 is not recorded as
fully passed because environment-variable access was blocked, the node
upgrade check did not identify an outdated node, and the 1-minute timing
and expected 404 test outcomes were not verified.

## 4. Follow-up items

-   Ask the n8n administrator to review environment-variable access for
    the hosted instance.
-   Re-run the health check after the endpoint configuration and
    required API access are available.
-   Perform the 1-minute cadence measurement if the test-plan timing
    check is required.
-   Revisit node migration only if an outdated node or deprecated JSON
    key is identified.
-   Keep credentials and webhook secrets out of GitHub.
