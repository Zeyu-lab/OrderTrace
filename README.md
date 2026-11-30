# OrderTrace

**A local testbed for reliable order synchronization between a storefront and a warehouse.**

**Current milestone:** Alpha 0.1

**Status:** Repository scaffold complete. Implementation is pending.

The first implementation checkpoint is to start the Express API on localhost, send one synthetic order to `POST /webhooks/orders`, and verify that the response includes `status: received` and the original event and order IDs.

## The problem

A warehouse can save an order successfully while the storefront times out waiting for a response. The storefront then retries the same webhook. The warehouse needs to acknowledge the retry while keeping exactly one fulfillment task for the order.

OrderTrace will reproduce this failure over HTTP on localhost, check the results in SQLite, and generate a report that explains what happened. All scenarios use synthetic orders.

## First milestone

1. Send two orders to a local Express endpoint.
2. For each order, simulate a timeout after SQLite commits the fulfillment task but before the sender receives a response.
3. Retry each order with its original event ID.
4. Verify that **four HTTP requests result in exactly two fulfillment tasks**, one for each expected order ID.
5. Generate a local report that groups the two timeouts and shows the timeline for each order.

The test passes when SQLite contains exactly one fulfillment task for each order. The simulated timeouts are expected and appear in the report.

## Planned design

| Component | Responsibility |
| --- | --- |
| Scenario runner | Generate test orders, inject a failure on a specified attempt, and retry with the same event ID. A random seed will make larger batches reproducible. |
| Warehouse REST API | Receive orders at `POST /webhooks/orders`. Use a SQLite transaction and unique constraints to prevent duplicate fulfillment tasks. |
| Log analyzer | Read structured JSON logs. Link requests by event ID, distinguish attempts by attempt ID, and group errors by processing stage and cause. |
| Tests and CI | Verify HTTP behavior and SQLite state in integration tests. Test error grouping separately. Run the same tests in GitHub Actions and retain the report and raw logs on both success and failure. |

## Planned test cases

| Scenario | Expected outcome |
| --- | --- |
| Normal delivery | Each order produces one fulfillment task. |
| Timeout after a successful write | The retry receives an acknowledgement and the order still has one fulfillment task. |
| Concurrent deliveries of the same event | Both requests finish with exactly one fulfillment task in SQLite. |
| Retries exhausted | The report identifies the unsynced order, the number of attempts, and the last error. |

The report will list missing or duplicate order IDs, link each finding to the relevant log entries, and include a command to rerun the scenario locally.

**Stack:** Node.js, Express, SQLite, and GitHub Actions. The API and database run locally, and the report is saved as a local file. GitHub Actions will run the same checks when code is pushed.
