# Incident: 2026-12-02 09-32-22

## Summary

```md
Between 09:32:22 and 09:37:25 on 2026-12-02, pizza orders placed through JWT Pizza failed. During this window, 7 orders returned a 500 error with the message "Failed to fulfill order at factory." The event was triggered by chaos injected at the JWT Pizza Factory, the external vendor service that fulfills orders. The factory began rejecting order requests, and JWT Pizza Service passed those failures on to customers. No JWT Pizza code or deployment change caused the incident.

The event was detected by an engineer watching the Grafana dashboard, where the HTTP errors and pizza creation failures graphs rose from a steady zero. The configured error-rate alert did not fire, because its threshold was above the error rate this incident produced. The engineer confirmed the cause in the HTTP logs, where every failed response contained a link to end the chaos. Following that link ended the failures. This was a low-severity, short-lived incident that affected pizza ordering only; menu, login, and other endpoints continued to work.
```

## Detection

```md
This incident was detected manually, not by an alert. The on-call engineer had the Grafana dashboard open throughout the test window and noticed the HTTP errors and pizza creation failures panels rise from a consistent zero less than a minute after the first failed order at 09:32:22. The engineer then opened the HTTP logs panel and found requests to the order endpoint returning 500 with the message "Failed to fulfill order at factory," each containing a link to 'end the chaos'. Latency was slightly elevated during the incident, but because it was already elevated before the incident it was not a useful signal on its own.

The configured error-rate alert did not fire. It was set to trigger above 2 errors per minute, but the incident produced only 7 errors over about 5 minutes (roughly 1.4 per minute on average), so the threshold was never crossed. Detection depended entirely on a person watching the dashboard, which would not work outside of a monitored test window.

To reduce time-to-detection, the alert rules will be changed to fire on any sustained increase in pizza order failures, such as at least one failed order within a 5-minute window, instead of requiring a high rate of errors. With that rule, the on-call engineer would have been paged within one evaluation interval of the first failure regardless of whether they were looking at the dashboard.
```

## Impact

```md
For approximately 5 minutes, between 09:32:22 and 09:37:25 on 2026-12-02, customers attempting to order a pizza received an error instead of an order confirmation. 7 pizza orders failed during this window. Customers saw the message "Failed to fulfill order at factory." Other functionality, including viewing the menu and logging in, was not affected.

No support cases or social media reports were received in relation to this incident.
```

## Timeline

```md
All times are in MST on the day of 12/2/26

09:32:22: first failed order occurred
09:32:27: Grafana graphs and logs updated
09:33:01: on-call engineer observed change in error graph
09:36:50: engineer debugging, looking through logs, error logs noted with link in resBody 
09:37:25: last failed order
09:37:34: followed given link, chaos ended
09:38:19: noted errors returned to 0 and pizza orders succeeding
09:42:21: grafana alerts updated to alarm on observed incident metrics
```

## Response

```md
The on-call engineer assigned at that time was working on various projects while having the Grafana dashboard pulled up in their sight. As mentioned, no alerts went off and no other engineers were assigned to monitoring so the on-call engineer alone responded to the logged errors. Due to the nature of the other projects they were unable to debug and resolve the issue immediately upon noticing them, increasing response time, but reacted appropriately to them as soon as they became able.
```

## Root cause

```md
The JWT Pizza Factory, an external dependency, was put into a failure mode through chaos injection and began rejecting order fulfillment requests. JWT Pizza Service has no fallback when the factory rejects an order, so each rejected order was returned to the customer as a 500 error. No defect in JWT Pizza Service code or its recent deployments triggered the failures necessarily, but better preventative measures should have been in place to more gracefully handle such dependency failures. 
```

## Resolution

```md
The incident was resolved by following the chaos termination link included in the failed HTTP responses. This disabled the injected failure at the JWT Pizza Factory, allowing the external service to begin accepting order fulfillment requests again.

After following the link at 09:37:34, the engineer monitored the Grafana dashboard to verify recovery. By 09:38:19, HTTP errors had returned to zero and pizza orders were succeeding again. This confirmed that the factory was operational and JWT Pizza Service had recovered without requiring a code change, deployment, or restart.

Recovery could have been faster if the engineer had immediately investigated the failed requests and followed the provided chaos termination link. However, detection and response were delayed because no alert fired and the engineer was occupied with other work.
```

## Prevention

```md
This incident exposed a weakness in how JWT Pizza Service handles failures from external dependencies. Because the service has no fallback when the JWT Pizza Factory rejects an order, any similar factory outage or failure could result in customers being unable to place orders. Similar incidents could occur if the factory experiences downtime, rejects requests, or becomes temporarily unavailable. To prevent this kind of incident from having the same customer impact in the future, the service should be improved to handle external dependency failures more gracefully. Potential improvements include implementing retry logic with appropriate limits, adding timeouts, and providing clearer error handling when the factory cannot fulfill an order. Future tests should also verify that these protections work as expected.
```

## Action items

1. **Improve error-rate alerting**
    - **Owner:** Monitoring/DevOps Engineer
    - **Due:** 2026-12-05
    - Update Grafana alert rules to detect sustained pizza order failures, even when the error rate is low. Verify that an alert fires during a simulated factory failure.

2. **Improve external dependency error handling**
    - **Owner:** JWT Pizza Development Team
    - **Due:** 2026-12-09   
    - Investigate implementing retry logic with appropriate limits and timeouts when the JWT Pizza Factory rejects or fails to respond to an order request. Ensure failures are handled gracefully instead of being passed directly to customers as unhandled server errors.

3. **Expand chaos testing**
    - **Owner:** QA Engineer
    - **Due:** 2026-12-12
    - Perform additional chaos tests against the JWT Pizza Factory to verify that JWT Pizza Service responds appropriately to external dependency failures and successfully recovers when the dependency becomes available again.

4. **Document incident response procedures**
    - **Owner:** DevOps Team
    - **Due:** 2026-12-05
    - Document how engineers can identify and terminate injected chaos, including where to find the termination link in HTTP logs and which Grafana panels should be monitored during recovery.