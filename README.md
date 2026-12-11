# How to make a system production-ready

**10 phases · 62 checks** for taking a service from design to a monitored release.

Start with one task your users depend on, such as placing an order. Trace it through the system, test what happens when a dependency fails, and practice restoring service before launch.

[Design](#design) · [Build](#build) · [Test](#test) · [Operate](#operate) · [Launch](#launch) · [Release review](#release-review)

> Copy the checklist into a release issue. Attach evidence for each completed check, such as a test report, dashboard or recovery drill. If a check does not apply, record why.

<a id="design"></a>
## 🧭 1. Define what needs to work

![A client request passes through a gateway and service to a database. Metrics, logs and traces cover the entire path.](docs/request-path.svg)

- [ ] **01** List critical user journeys, expected traffic and peak demand.
- [ ] **02** Set measurable targets for availability, latency, error rate and recovery.
- [ ] **03** Map each journey to its APIs, data stores and external dependencies.
- [ ] **04** Identify single points of failure and decide where redundancy or a fallback is needed.
- [ ] **05** Separate development, test, staging and production data, credentials and access.

**Example target** — Over 30 days, 99.9% of valid checkout requests succeed and 95% finish within 500 ms. Choose thresholds that reflect your users’ needs.

<a id="build"></a>
## 🧰 2. Make changes safe to review

- [ ] **06** Run formatters, linters and applicable type checks in continuous integration (CI).
- [ ] **07** Return useful errors without exposing stack traces or sensitive details.
- [ ] **08** Validate input types, sizes and ranges at each trust boundary.
- [ ] **09** Keep environment settings outside the code and validate them at startup.
- [ ] **10** Lock dependency versions, remove unused packages and scan for vulnerabilities.
- [ ] **11** Require review and passing checks before merging changes.

## 🔐 3. Protect users and data

- [ ] **12** Verify identities and test session expiration and revocation.
- [ ] **13** Enforce permissions on the server. Test that one user cannot access another user’s records.
- [ ] **14** Encrypt traffic with TLS and protect sensitive data at rest.
- [ ] **15** Store credentials in a secret manager and practice rotating them.
- [ ] **16** Limit request rates and payload sizes on expensive or exposed endpoints.
- [ ] **17** Test the application and infrastructure for security flaws. Fix critical findings before release.
- [ ] **18** Document applicable privacy obligations, retention periods and deletion procedures.

## 🗄️ 4. Keep data recoverable

- [ ] **19** Inspect slow queries and verify index choices against realistic data volumes.
- [ ] **20** Rehearse versioned migrations while old and new application versions run together.
- [ ] **21** Automate encrypted backups, restrict access and alert on missed backups.
- [ ] **22** Restore a backup in isolation and verify real records through the application.
- [ ] **23** Use constraints and transactions to keep data consistent under concurrent writes.

<a id="test"></a>
## 🧪 5. Test normal and failure scenarios

- [ ] **24** Unit-test business rules, edge cases and invalid inputs.
- [ ] **25** Test integrations with databases, queues and external APIs.
- [ ] **26** Automate end-to-end tests for the critical journeys from phase 1.
- [ ] **27** Run expected peak traffic and compare latency and errors with your targets.
- [ ] **28** Increase load in a controlled environment until saturation. Verify recovery as load drops.
- [ ] **29** Simulate slow, unavailable and partially failing dependencies.
- [ ] **30** Have a product owner or representative user verify the acceptance criteria.

**Try this failure case** — A payment succeeds, but the response times out. Retry with the same operation ID and verify that the customer sees one order and one charge.

## 📦 6. Make deployments repeatable

- [ ] **31** Define infrastructure in version control and review planned changes.
- [ ] **32** Build one versioned artifact and promote that same artifact through staging and production.
- [ ] **33** Automate build, test and deployment steps in a CI/CD pipeline.
- [ ] **34** Verify DNS, certificate renewal, firewall rules and traffic routing.
- [ ] **35** Set CPU, memory, storage and connection limits based on load tests.
- [ ] **36** Check that unready instances stop receiving traffic and stalled instances can recover.
- [ ] **37** Rehearse rollback and verify that the previous version can read the migrated data.

## ⚙️ 7. Handle overload and partial failures

- [ ] **38** Cache measured bottlenecks and define when cached data expires or gets invalidated.
- [ ] **39** Test scaling and check whether downstream systems can handle the extra traffic.
- [ ] **40** Bound dependency calls with timeouts that fit the overall request deadline.
- [ ] **41** Retry only transient, safe-to-repeat operations. Cap attempts and add randomized backoff.
- [ ] **42** Isolate failing dependencies with concurrency limits or circuit breakers.
- [ ] **43** Deduplicate repeated writes using operation IDs or idempotency keys.
- [ ] **44** Drain traffic and finish or safely requeue work before shutdown.

<a id="operate"></a>
## 📊 8. Make failures visible

- [ ] **45** Collect structured logs with request IDs and redact secrets and personal data.
- [ ] **46** Measure latency, traffic, errors and resource saturation.
- [ ] **47** Trace requests across service boundaries to locate slow or failed calls.
- [ ] **48** Show user outcomes, system health and deployment markers on one dashboard.
- [ ] **49** Trigger a test alert and confirm the right responder receives an actionable runbook.
- [ ] **50** Set spending alerts and track which resources drive costs.

## 🛟 9. Practice recovery

- [ ] **51** Document the architecture, APIs, configuration and deployment process.
- [ ] **52** Write runbooks with diagnosis steps, recovery actions and verification checks.
- [ ] **53** Assign incident ownership, escalation contacts and communication duties.
- [ ] **54** Set a recovery time objective (RTO) for downtime and a recovery point objective (RPO) for data loss.
- [ ] **55** Time a recovery drill and compare the restored data and elapsed time with both objectives.
- [ ] **56** Assign owners for patching, dependency upgrades and capacity reviews.

<a id="launch"></a>
## 🚀 10. Roll out gradually

![Send a small share of traffic to the new version. Compare errors, latency and success with the stable version. Expand if healthy or stop and recover if performance regresses.](docs/rollout.svg)

- [ ] **57** Run smoke tests against the release artifact in production-like staging.
- [ ] **58** Resolve launch blockers and document remaining risks, owners and deadlines.
- [ ] **59** Start with a small group of users or instances. Define thresholds and an observation window before expanding.
- [ ] **60** Compare the new and stable versions on errors, latency and user outcomes at each stage.
- [ ] **61** If thresholds are breached, pause expansion, follow the recovery plan and verify service health.
- [ ] **62** Review the release with the team and turn incidents or user feedback into follow-up work.

## Release review

Use these questions to make the final go/no-go decision.

| Question | Evidence to bring |
| --- | --- |
| Can users complete the critical journeys at peak load? | End-to-end results and a load report against the agreed targets |
| Are access controls effective? | Permission tests and a reviewed security report |
| Will the team notice a regression? | A live dashboard and a test alert acknowledged by the responder |
| Can the team reverse the release safely? | A rollback rehearsal with the current database schema |
| Can the team recover lost data in time? | A restore report showing actual downtime and data loss |
| Who decides when to stop? | A named release owner, stop thresholds and an escalation contact |

**Hold the release** if a critical journey fails, a critical security issue remains open or the team cannot recover safely.
