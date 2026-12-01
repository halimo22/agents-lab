# On-call

Every backend engineer joins the on-call rotation after their first 90 days.

## Rotation

The rotation is **one week long** and the handover happens **every Monday at 11:00 Lisbon time**. There is always a primary and a secondary on-call engineer. On-call engineers receive a stipend of **300 EUR per week**.

## Paging and escalation

Alerts are sent through **Beacon**. If production is down, page the primary on-call with `/beacon page primary` in Cosmos.

1. The primary on-call must acknowledge within **10 minutes**.
2. If not acknowledged, Beacon escalates to the secondary.
3. After **30 minutes** without acknowledgement, Beacon escalates to the engineering manager on duty.

## Severity levels

- **SEV1**: Orbit is down or customer data is at risk. All hands, status page updated every 30 minutes.
- **SEV2**: A major feature is degraded for many customers. Fix within 4 hours.
- **SEV3**: Minor issue with a workaround. Fix within 3 business days.

## After an incident

Every SEV1 and SEV2 gets a blameless postmortem within **5 business days**, using the postmortem template in the `incidents` repository.
