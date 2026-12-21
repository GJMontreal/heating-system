# Architecture decision records

One file per decision that changes how the services fit together. Number them in order and never renumber. A decision that replaces an earlier one gets a new record, and the old record's status changes to `Superseded by NNNN`.

Statuses: Proposed, Accepted, Superseded by NNNN.

Write the record before the work starts. A Proposed record says what the change will be and why. The user accepts it, then the work begins. When the work ships, the record's status stays Accepted and its Consequences section gets what turned out true. A change with no record has no agreed reason.

Write a record when a change adds or removes a service, a redis key, a write path, a deploy path or a standing rule. Copy `template.md`. The diagram in `docs/architecture.drawio` is kept by hand and is not a record.

| No. | Title | Status |
| --- | --- | --- |
| [0001](0001-alarm-through-homekit.md) | Raise alarms through a HomeKit sensor | Accepted |
| [0002](0002-alarm-service-and-settings.md) | A separate alarm service and settings saved by heating-web | Accepted |
| [0003](0003-develop-is-the-development-branch.md) | `develop` is the development branch | Accepted |
| [0004](0004-plugin-deploy-by-link-switch.md) | Deploy the plugin by staging a folder and moving the link | Accepted |
| [0005](0005-push-and-tag-need-approval.md) | Every push and tag needs the user's approval | Accepted |
| [0006](0006-boost-in-homekit.md) | Show boost as a separate accessory per zone | Accepted |
| [0007](0007-default-boost-length-in-the-web-interface.md) | Edit the default boost length in the web interface | Accepted |
| [0008](0008-alarm-notification-through-ntfy.md) | Send alarm notifications through ntfy | Proposed |
| [0009](0009-outside-temperature-fetcher-service.md) | Fetch the outside temperature in a separate service | Accepted |
