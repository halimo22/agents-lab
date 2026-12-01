# Deployments

All services are deployed with **Launchpad**, our internal deployment tool. Never deploy by hand with `kubectl`.

## Deploy windows

Production deploys are allowed **Monday to Thursday, 10:00 to 16:00 Lisbon time**. There are **no production deploys on Fridays, weekends, or public holidays in Portugal** ("Friday freeze"). Staging can be deployed at any time.

Emergency fixes outside the window need approval from the on-call incident commander in Beacon.

## How to deploy

1. Make sure CI is green on `main` and your pull request has the required approvals.
2. Run `lp ship <service> --env staging` and check the staging dashboard for 15 minutes.
3. Run `lp ship <service> --env prod`. Launchpad does a canary release to 5% of traffic for 20 minutes, then rolls out to 100% automatically if error rates stay below 1%.

## Rollbacks

Run `lp rollback <service> --env prod`. It redeploys the previous version in under 2 minutes. Roll back first and debug later: if in doubt, roll back.

## Release captain

Each week one engineer is the **release captain**. They approve deploys that touch more than one service and run the Thursday 15:00 release review. The rotation is listed in the `#release-captain` channel in Cosmos.
