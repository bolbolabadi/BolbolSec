# EUVD-2026-154656: EduSoho Homework Result IDOR Exposes Student Data

![EUVD-2026-154656: EduSoho Homework Result IDOR Exposes Student Data](http://vulners.com/static/img/euvd.png)

## Executive summary

EUVD-2026-154656 describes an insecure direct object reference (IDOR) in EduSoho through version 25.4.2. The vulnerability is located in `HomeworkResult::get` and affects the authorization boundary between students and individual homework-result records.

According to the available advisory, an authenticated student enrolled in a course can retrieve another student's homework result by submitting an arbitrary record identifier. Because the affected identifiers are described as sequential, the attacker may be able to enumerate nearby `homeworkResultId` values rather than relying on prior knowledge of the target record.

This is primarily an authorization failure rather than an authentication bypass. The attacker requires a valid account and relevant course enrollment, but those prerequisites do not establish ownership of a particular homework result. Potentially exposed information includes finished or reviewing answers, scores, per-question results, and teacher comments.

The supplied intelligence does not report exploitation in the wild, affected deployments, malicious activity by a threat actor, proof-of-concept code, or incident counts. It also does not provide a confirmed fixed version, CVSS vector, CWE assignment, or vendor confirmation. The source's informational severity label and technical score of 0/100 reflect missing linked vulnerability records rather than evidence that the described access-control weakness has no practical effect.

## Affected systems

- **Product:** EduSoho
- **Affected versions:** EduSoho through 25.4.2
- **Vulnerable functionality:** `HomeworkResult::get`
- **Weakness class:** Insecure direct object reference
- **Reference:** EUVD-2026-154656
- **Required access:** Authentication and enrollment in the relevant course

The available source does not identify a specific release that resolves the issue. Confirming remediation therefore requires verification through EduSoho's official distribution or support channel and examination of the authorization behavior in the deployed version.

## Detailed analysis

### Root cause

The affected retrieval path appears to accept a client-controlled homework-result identifier without adequately confirming that the requesting user owns the record or holds an explicitly authorized role. Course membership and authentication can establish that a user may reach the homework-result feature, but they should not automatically grant access to every result associated with that course.

A correctly implemented authorization decision would need to bind the requested record to the authenticated user's role and relationship to the assignment. Relevant checks may include the student's ownership of the result and permission for an assigned teacher or administrator to retrieve it.

### Attack path

The described attack requires little technical sophistication:

1. An attacker authenticates as a student and enrolls in a course.
2. The attacker requests homework-result data through the affected functionality using a client-controlled `homeworkResultId`.
3. The attacker tests nearby identifiers where those identifiers are sequential.
4. The server may return records belonging to other students if it does not enforce record-level authorization.

No injection technique, elevated privilege, victim interaction, or complex tooling is indicated in the available advisory. The key weakness is the ability to cross an object-level authorization boundary with an otherwise legitimate account.

### Potential exposure

Depending on the targeted record and endpoint response, exposed educational data may include:

- Finished or reviewing answers
- Scores
- Per-question results
- Teacher comments

The source does not establish whether all affected deployments expose every listed data category, nor does it quantify the number of records or users at risk.

### Exploitation and threat activity

Exploitation is credible from a technical perspective because sequential identifiers are described as enumerable and the attacker only needs ordinary student access. Nevertheless, the provided context contains no evidence of exploitation in the wild. There is also no information about malicious campaigns, incident counts, affected deployment counts, or threat-actor attribution.

The absence of linked vulnerability records explains the source's technical risk score of 0/100, but it does not negate the consequences described by the advisory. A valid account and enrollment limit who can attempt the attack, while sequential identifiers and missing object-level checks make successful discovery plausible for an insider or a compromised student account.

## Mitigation

### Remediation

Obtain an updated EduSoho release from the official vendor channel and verify that it includes server-side authorization for `HomeworkResult::get`. The supplied context does not name a fixed version, so organizations should not assume that a release newer than 25.4.2 automatically addresses the issue without validating the affected code path.

For every requested `homeworkResultId`, the server should confirm one of the following relationships before returning data:

- The result belongs to the authenticated student.
- The requester is the assigned teacher or another explicitly authorized role.
- The requester is an administrator with a documented need to access the result.

The ownership and role check should occur before any answer, score, comment, or per-question data is returned. Client-side validation, hidden form fields, or unpredictable identifiers are not substitutes for server-side authorization.

### Temporary workaround

If a vendor-fixed release cannot be deployed promptly, restrict the affected homework-result retrieval path to trusted roles or temporarily disable student access to it. A narrowly scoped server-side middleware change can validate the relationship among the authenticated user, course enrollment, assignment, and requested `homeworkResultId`.

Unauthorized and nonexistent records should produce equivalent generic responses so that valid identifiers are not disclosed through differences in application behavior.

### Detection and review

Operational logging can help determine whether the weakness has been exercised. Relevant events include:

- The authenticated user ID
- The requested `homeworkResultId`
- The course or assignment context
- The authorization decision
- Repeated requests for records not owned by the requester
- Broad or consecutive identifier enumeration

High-volume identifier sequences and repeated cross-student denials warrant review. Relevant application, reverse-proxy, and database logs should be preserved before remediation because the available source does not indicate whether historical access has occurred.

## Expert insight

The important distinction in this case is between course-level access and object-level authorization. Enrollment establishes a legitimate relationship to a class, but it does not imply permission to inspect every student's submission. A robust design treats the assignment, result, owner, and authorized educator as separate authorization dimensions and evaluates them on the server for each request.

The practical severity comes from the combination of low attack complexity, a broad set of potentially sensitive educational records, and sequential identifiers that can simplify enumeration. The requirement for an authenticated enrolled account reduces the attacker population and makes the issue closer to an insider-access scenario, but it does not remove the confidentiality impact. Missing exploitation evidence should not be interpreted as evidence of safety.

## Actionable recommendations

1. Verify whether the deployed EduSoho version is 25.4.2 or earlier and inventory the instances that expose the affected homework-result functionality.
2. Review `HomeworkResult::get` for server-side ownership and role checks before response generation.
3. Confirm through EduSoho's official distribution or support channel which release fixes the vulnerability; no fixed version is identified in the provided context.
4. Apply the vendor fix when available and regression-test cross-student access using multiple accounts and adjacent `homeworkResultId` values.
5. If remediation is delayed, restrict the affected path to trusted roles or enforce a narrowly scoped authorization middleware change.
6. Normalize not-found and access-denied responses to avoid confirming valid record identifiers.
7. Review and preserve application and proxy logs, then monitor for repeated requests involving identifiers outside the requester's ownership boundary.
8. Treat compromised student credentials as a relevant investigation scenario because valid enrollment satisfies the stated access prerequisite.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-154656-edusoho-homework-result-idor-exposes-student-da-2ecb71)

#EduSoho #IDOR #BrokenAccessControl #StudentDataExposure #Cybersecurity