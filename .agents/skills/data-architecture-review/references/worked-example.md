# Worked example

## Proposal

A synthetic operations team proposes a daily batch pipeline for a dashboard. The source export lands at 07:30 UTC and the dashboard refreshes at 08:00 UTC. The requirements say, "The dashboard should show near real-time data during operations hours." ADR-001 chooses daily batch because the source currently exports once a day. Its review condition is "revisit if volume grows." The ingestion team owns the pipeline.

## Example review

The daily batch design can support a morning snapshot. Its fit for the dashboard depends on how fresh the data needs to be during operations hours.

1. **Confirm the dashboard's maximum data age.** The requirement says "near real-time", while the proposed source exports once a day. Ask the dashboard owner, "How old can a source change be when it appears on the dashboard during operations hours, and what happens if it arrives later?" Agree how to measure age from source commit to dashboard visibility. Use that target to evaluate both the source export frequency and the dashboard refresh.
2. **Give ADR-001 an observable review trigger.** "Revisit if volume grows" leaves the ingestion team without a condition to check. A possible trigger is "The ingestion team reopens ADR-001 if the batch misses the 08:00 UTC dashboard refresh on three of the last seven scheduled runs." Confirm the threshold with the owner. Investigate the cause when the trigger fires before deciding whether the architecture needs to change.
