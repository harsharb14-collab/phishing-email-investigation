# Phishing Investigation Report — Training Case 001

## Executive summary
A synthetic email impersonating an IT helpdesk requests immediate mailbox verification and directs the recipient to a defanged URL. The reply-to address differs from the sender address. These are phishing indicators. The sample contains no attachment and provides no full transport headers or authentication results.

## Scope and evidence
- Evidence: `sample_email/suspicious_email.eml`
- IOC register: `data/ioc_register.csv`
- Case type: simulated phishing email
- Environment: fictional training data only

## Observations
1. The message uses an urgent suspension threat to pressure the recipient.
2. The visible sender claims to be IT Helpdesk.
3. The Reply-To address uses a different domain from the From address.
4. The body contains a credential-verification lure with a defanged URL on a reserved `.test` domain.
5. No attachment, sending IP, or full Received/authentication headers are present in the sample.

## Assessment
**Disposition: Suspicious — likely phishing (training sample).**

Confidence is based on the social-engineering language, reply-to mismatch, and credential-harvesting theme. SPF, DKIM, and DMARC cannot be evaluated from this sample because authentication-result headers were not supplied. The actual sending infrastructure cannot be attributed.

## Recommended response
- Quarantine the message and search for matching copies in the mail environment.
- If a real user interacted with a credential page, follow the organization's account-compromise playbook, including password reset and session revocation as appropriate.
- Block confirmed indicators only after validation and according to organizational policy.
- Notify the recipient through a trusted channel.
- Preserve message headers and relevant logs for further investigation.

## Limitations
This is a synthetic exercise. The domains are reserved for testing, the URL is defanged, and no live threat intelligence lookups were performed. No real-world attribution is claimed.

## Analyst conclusion
The sample demonstrates a repeatable email-triage process: preserve evidence, inspect sender identity, identify social-engineering cues, extract IOCs, state uncertainty, and recommend proportionate containment.
