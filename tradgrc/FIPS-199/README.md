# FIPS 199 categorization  
Three federal systems are stuck until someone says how bad it would be if each one failed. You rate them, hold your ground with the people who want a different answer, and hand Elena Marsh a memo she can sign on Friday.  

## Categorization memo  
To: Elena Marsh, Authorizing Official  
Re: FIPS 199 categorizations for Friday  

## Method  
- Each objective rated on its own, against FIPS 199's wording.  
- Impact, not likelihood. Major financial loss reaches High without any harm to life.  

## BenefitPortal  
SC BenefitPortal = {(confidentiality, High), (integrity, Moderate), (availability, Moderate)}  
Overall: High  
- Information types: applicant identity and income records; eligibility determinations; public program information  
- Confidentiality: Applicant identity and income records, raised from Moderate to High: about two million people's SSNs and income in one place would cause severe harm if they leaked together.  
- Integrity: Eligibility determinations, kept at Moderate: a wrong decision delays or denies one applicant's benefit until an appeal puts it right, which is serious but recoverable.  
- Availability: Eligibility determinations, Moderate: an outage stops applications and decisions, which is serious for applicants but recoverable.  

## InternalScheduler  
SC InternalScheduler = {(confidentiality, Low), (integrity, Low), (availability, Low)}  
Overall: Low  
- Confidentiality: These would cause very limited harm so I am setting them to Low.  
- Integrity: A wrong or corrupted booking means two teams find another room: a minor inconvenience.  
- Availability: Brief downtime means staff book rooms by email for a morning: a minor inconvenience.  
- Sam Ortiz proposed Moderate because it holds names. Not adopted: the names would do limited harm if they leaked.  

## EmergencyAlertSystem  
SC EmergencyAlertSystem = {(confidentiality, Low), (integrity, High), (availability, High)}  
Overall: High  
- Confidentiality: A leak exposes little that isn't public within the hour, and the staging point moves with the response: limited harm.  
- Integrity: A false alert is acted on before any correction lands, and could send a crew into the spill: harm that could cost lives.  
- Availability: Forty minutes down mid-incident means an evacuation order doesn't reach a crew inside the plume: harm that could cost lives.  

## Reviewed before Friday  
- Public grants portal: returned to the team  
- Door badge system: ready for your signature  
- Travel booking system: returned to the team  
- Staff time-tracking app: returned to the team  

## Owner's request  
Greg Tolliver, the system owner, asked for Moderate because High adds controls before the March launch. Kept at High: the level follows the harm a leak of two million applicants' records would cause. The cost question goes to control selection, where controls can be tailored with a written reason.  

---
Reviewed and approved by Elena Marsh, Authorizing Official, Friday 9:20 AM.  
