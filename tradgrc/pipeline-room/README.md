# gov-review.log  Summit Analytics Platform, pre-assessment governance review  

## Tuesday  
08:20  run   sbom query --pkg super-logger --range 1.0.0..2.4.7 --releases retained-24mo --return service,depth  
08:20  ok    2 services: audit-export 2.3.1 direct, warehouse-loader 2.3.1 transitive  
08:30  run   reach mark audit-export=reachable warehouse-loader=not-reachable  
08:30  ok    audit-export reachable; warehouse-loader not reachable, POAM-tracked  
08:40  run   cve route CVE-2026-0419 --path fix-and-verify  
08:40  ok    fix and verify; same-day note to Sam; assessment not blocked  
08:45  run   ticket cut CVE-2026-0419 --owners tom,aria --comms me --poam renee --patch-within 4h  
08:45  ok    patch within 4 hours; Tom patches, Aria deploys, Renee updates the POAM  
12:10  run   sbom verify audit-export --expect super-logger@2.4.8 --sweep 1.0.0..2.4.7 --attach note-to-sam  
12:10  ok    audit-export resolves super-logger 2.4.8; no service left on 1.0.0..2.4.7  
12:12  sent  note to Sam Reyes: CVE-2026-0419 fixed and verified the same day, new SBOM attached  
12:30  spec  source-control: auth changes need two named reviewers and a signed commit; Renee keeps the reviewer set  
12:30  spec  sast: no input-validation defects in PII or agency-user code paths (SI-10), whatever the tool calls them  
12:30  spec  sca: no reachable CVSS 7.0+ in a PII path when a patch exists (SI-2 and RA-5); the rest POAM-tracked  
12:30  spec  iac: every resource type in the boundary mapped in the SSP and scanned, or it does not deploy  
12:30  spec  container-artifact: SLSA L2 provenance verified and Trivy-scanned, or the image does not deploy
12:30  spec  deployment: every gate passing, the post-deploy suite green within 30 minutes, or roll back  
14:00  run   test AC-2 policy against 3 cases written from its spec  
14:00  ok    AC-2: merged the version passing 3 of 3; the other two not merged  
14:00  run   test AU-12 policy against 4 cases written from its spec  
14:00  ok    AU-12: merged the version passing 4 of 4; the other two not merged   
14:00  run   test SC-7 policy against 4 cases written from its spec  
14:00  ok    SC-7: merged the version passing 4 of 4; the other two not merged  
15:00  gap   sast scope: specification gap  
15:00  gap   sast threshold derivation: compliance first  
15:00  warn  sast configuration currency: encoding drift  
15:00  warn  sast exception list hygiene: encoding drift  
15:00  ok    sca scope: passing  
15:00  ok    sca threshold derivation: passing  
15:00  ok    sca exception list hygiene: passing  
15:00  ok    sca configuration currency: passing  
16:15  run   git log infra/ ssp/mapping.yaml  
16:15  hold  iaas_container_registry_repository: not in the SSP mapping or the Checkov scope  
16:15  hold  iaas_container_registry_iam_policy: not in the SSP mapping or the Checkov scope  
16:15  hold  iaas_container_registry_replication: not in the SSP mapping or the Checkov scope  
16:15  hold  iaas_container_registry_lifecycle_policy: not in the SSP mapping or the Checkov scope  
16:15  hold  any deploy touching these waits for authorization-engineer review  
17:00  ok    AC-2(3) Disable Inactive Accounts: confirms it  
17:00  gap   AC-6(7) Quarterly Privileged Access Review: presence only  
17:00  warn  CP-4 Contingency Plan Testing: a person judges  
17:00  ok    AU-12 Audit Record Generation (deploy events): confirms it  
17:00  warn  IR-4 Incident Handling: quality of containment decisions: a person judges  
17:00  ok    CM-2 Baseline Configuration drift: confirms it  
17:00  gap   testability review five months overdue; registry control area has no automated test  
18:00  ok    next sprint, sprint planning: bring specifications before planning  
18:00  ok    next sprint, mid-sprint review: renegotiate the spec collaboratively  
18:00  ok    next sprint, pre-deploy gate review: review the implementation against the specification  
18:00  ok    next sprint, sprint retrospective: take the feedback into the spec process  

## Wednesday  
07:00  ok    gate sast: closed overnight, scope covers every service, threshold from SI-10  
07:05  run   gate iac: close before Thursday, map the four types and widen the Checkov scope  
07:05  warn  gate cac: escalate to Sam with a bound, testability review Monday with Renee and Tom  
09:00  ok    gate iac closed: four types mapped and scanned, evidence attached  
09:05  sent  authorization currency statement to Sam Reyes  
09:42  warn  Sam Reyes asked to regroup before the assessment  

## Specs written Tuesday, in full  

Source control  
Changes to authentication-touching code shall require two named-reviewer approvals and a signed commit; all other changes shall require one named-reviewer approval. The named-reviewer set for authentication changes shall be maintained by Renee (ISSO) and reviewed quarterly.  

**SAST**  
Summit shall not deploy code containing input-validation defects in code paths that handle agency-user input or grants-recipient PII (per SI-10). A finding meeting that scope, regardless of the SAST tool's own severity label, shall block the deployment unless an exception approved by the AO, with a documented compensating control, exists.  

**SCA**  
Summit shall not deploy a release whose third-party dependencies contain a CVE with CVSS ≥ 7.0 that is reachable in a code path that processes agency-user input or grants-recipient PII, when a patch is available, unless a risk acceptance approved by the AO documents the compensating control and a 30-day remediation date (per SI-2 and RA-5). Unreachable or non-PII-path findings are POAM-tracked, not blocking.  

**IaC**  
Every IaC resource type that creates infrastructure inside Summit's authorization boundary shall be (a) named in the SSP-to-IaC mapping, (b) covered by a Checkov policy traceable to a control in Summit's tailored 800-53 baseline, and (c) reviewed by the authorization engineer when added or modified. Resource types not in the mapping shall not deploy to production.  

**Container and artifact**  
Every container image deployed to Summit's production tenant shall be (a) signed with SLSA Level 2 provenance from the Vantage Point CI system, (b) verified against the SLSA attestation store before deploy, and (c) scanned with Trivy with no unmitigated critical CVEs in PII-handling layers per the SCA specification. Unverified or unscanned images shall not deploy.  

**Deployment**  
Promotion of a release to Summit's production tenant shall require: (a) the SCA, IaC, SBOM, and container specifications above all passing for the artifact under deploy, (b) the post-deploy compliance-as-code suite passing within 30 minutes of deploy, and (c) the deploy event signed and retained as the artifact the AO's monthly briefing references. A failure in (b) shall trigger an automatic rollback unless the on-call engineer documents a compensating action.  

## Sent to Sam Reyes, Wednesday 9:05 AM  

Sam, pre-assessment review complete. Gates 1, 2, 4 currently pass against the documented governance specifications (newly written this week and attached). Gate 3 closed: four container-registry resource types added to the SSP mapping and IaC scan scope, evidence attached. Gate 5: the quarterly compliance-as-code testability review is five months overdue; the nine existing tests still pass, but I cannot confirm coverage adequacy for the new container-registry control area until the review runs. The review is scheduled for next Monday, with Renee, Tom, and me. Until it lands, Summit's authorization confidence is bounded to: the existing nine controls remain testably enforced; the new container-registry control area is not yet covered by automated tests, with manual evidence available on request. Asking for your acknowledgment of that bound, not a remediation.  

Authorization Engineer  
