# Evaluating Natbox for a small AI automation project: an onboarding review

**Written for the natbox contest — 4 December 2026.**

Our experience at ARAZVERA TECHNOLOGIES started on 29 November 2026, when we evaluated Natbox as a possible low-cost Linux host for lightweight automation. We were looking for predictable monthly availability, remote administration and a way to test a small workload without committing to a paid server immediately.

## What we actually tried

We registered an account and reached the client dashboard successfully. At that time, the free trial had no available capacity. The account was active, but no server was provisioned, and we did not purchase a plan.

This is consequently an onboarding review, not a server performance review. We have not measured Natbox CPU performance, latency, throughput, uptime, SSH connectivity or WireGuard reliability.

## What prospective users should check

A small NAT-based Linux host can be a reasonable candidate for a lightweight agent, a scheduler or a simple service, provided its network model and resource limits match the workload. Before relying on it, we would check the following:

| Check | Why it matters |
| --- | --- |
| Provisioning availability | A published trial offer is not the same thing as immediately available capacity. |
| SSH access | Verify the actual host, assigned port and successful key-based authentication. |
| Shared IPv4 and IPv6 | Check port allocation and whether clients can reach the required service. |
| Memory and CPU | Measure the resident memory of the actual workload; do not assume a small host can run local AI models. |
| Restart recovery | Confirm that a lightweight service resumes correctly after an ordinary restart. |
| Network reliability | Measure reachability and latency from the intended client network over time. |

This checklist is a proposed evaluation plan, not a record of tests already performed.

## What worked, and what did not

Account creation and dashboard access worked for us. The lack of free-trial capacity prevented a practical evaluation. That distinction matters: an accessible dashboard is useful, but it does not demonstrate that a server is available or suitable for a real deployment.

A helpful improvement would be to show trial availability before registration and offer an optional notification when capacity returns, so prospective users can plan a test without repeatedly checking the dashboard.

## Conclusion

Natbox remains a candidate for a small infrastructure experiment, rather than a verified deployment target for our automation system. If we obtain a server, we would start with a small, isolated workload and report reproducible results before making any operational claims.

This note reflects our actual onboarding experience and uses AI-assisted editing and organization. No private infrastructure details, credentials or customer information are included.
