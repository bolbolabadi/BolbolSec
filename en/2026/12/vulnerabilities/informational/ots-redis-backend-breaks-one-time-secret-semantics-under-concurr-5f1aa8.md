# OTS Redis Backend Breaks One-Time Secret Semantics Under Concurrent Reads

![OTS Redis Backend Breaks One-Time Secret Semantics Under Concurrent Reads](http://vulners.com/static/img/osv_ghsa.png)

## Executive Summary

OTS deployments that use the Redis storage backend may fail to uphold the defining promise of a one-time secret service when two requests target the same secret concurrently. The backend reads a secret with `GET` and removes it in a separate `DEL` operation. Because those commands are not atomic, another request can execute its own `GET` during the interval between the two commands and retrieve the same payload.

The issue is technically real but has narrow practical consequences. An attacker would already need to know the secret URL or ID, have network access to the OTS instance, and either issue concurrent requests for a secret they are already authorized to access or win a very narrow race against the legitimate recipient. The advisory therefore characterizes the behavior as a violation of the one-time-read guarantee under artificial race conditions, not a mechanism for discovering or extracting arbitrary secrets.

## How the Race Condition Works

A one-time secret service is expected to make successful retrieval consume the secret. In the affected Redis implementation, the equivalent behavior is implemented as two sequential commands:

1. `GET` retrieves the secret value.
2. `DEL` removes the corresponding key.

If request A completes `GET` while request B reaches the same Redis key before request A completes `DEL`, both requests can receive the secret. The eventual deletion still occurs, but the intended property—only one successful read—has already been violated.

This differs from a single atomic Redis operation. A command such as `GETDEL`, where supported by the deployed Redis version, combines retrieval and deletion into one indivisible server-side action. An atomic Lua script executed with `EVAL` or `EVALSHA` can also provide the required serialization. The advisory excerpt does not state that OTS has implemented any of these approaches.

## Why the Practical Impact Is Limited

The defect does not create an enumeration oracle or reveal secret identifiers. An attacker cannot use this race condition to find valid URLs that they do not already know. Access to the OTS instance is also a prerequisite, and the attack must align with either an authorized user's request or another request involving the same known secret.

The most realistic abuse case is a party submitting several simultaneous requests for a secret URL that the party is already permitted to retrieve. Such a party may receive the payload more than once, but the behavior does not expand access beyond an identifier already known to that party. Racing an unrelated legitimate recipient is more difficult because the attacker must coordinate requests within a very small interval and has no described way to signal the target about when to act.

That makes the primary consequence a semantic and reliability failure rather than a broad confidentiality breach. Consumers that rely on a secret being exposed exactly once cannot treat the affected Redis backend as providing a strict guarantee.

## Affected Deployments and Unknown Version Scope

The reported scope is the OTS Redis storage backend. The provided context does not describe other OTS backends as affected, but it also does not enumerate alternative implementations or version boundaries.

No affected version numbers, patch release, fix commit, or configuration option are included in the source. The advisory metadata also states that no vulnerability records are linked, leaving the technical score at zero for scoring purposes. Consequently, operators should not infer from the available information that all OTS versions are affected, nor assume that a particular release contains a correction.

## Operational Significance

For most users, the risk is closer to an edge-case correctness defect than an emergency. It becomes more relevant where a one-time secret carries legal, financial, operational, or compliance significance and duplicate disclosure is itself prohibited. Even in those environments, the precondition of knowing the secret URL or ID materially limits the issue.

The absence of a documented patch or workaround in the provided context is important. Any discussion of `GETDEL`, atomic Lua execution, optimistic concurrency through `WATCH` and `MULTI`/`EXEC`, request serialization, or backend substitution is an engineering assessment of possible approaches rather than confirmation of an upstream remediation.

## Expert Insight

The central lesson is that one-time semantics depend on atomicity, not merely on deleting a secret immediately after retrieval. This pattern can look correct under ordinary testing and fail only when multiple workers, clients, or application instances reach the same key at nearly the same time.

For Redis, the preferred design is to move consumption into a single server-side atomic primitive whenever the supported Redis version provides one. This removes the interval in which the secret remains visible to competing requests. If `GETDEL` is unavailable, an atomic server-side script is the next logical option. Application-level locking can also serialize access, but distributed deployments must ensure the lock is shared and failure-safe; otherwise it may create false confidence rather than a durable guarantee.

The assessment remains informational because the known attack path does not disclose unknown secrets. That does not make the behavior irrelevant: systems advertising strict single-read semantics should test concurrent consumption, validate the behavior of the exact Redis and OTS versions deployed, and document whether duplicate retrieval under race conditions is accepted.


#OTS #Redis #RaceCondition #OneTimeSecret #Concurrency