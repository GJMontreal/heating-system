# Architecture decision records

One file per decision that changes how the services fit together. Number them in order and never renumber. A decision that replaces an earlier one gets a new record, and the old record's status changes to `Superseded by NNNN`.

Statuses: Proposed, Accepted, Superseded by NNNN.

Write a record when a change adds or removes a service, a redis key, a write path, a deploy path or a standing rule. Copy `template.md`. The diagram in `docs/architecture.drawio` is kept by hand and is not a record.

| No. | Title | Status |
| --- | --- | --- |
| [0001](0001-alarm-through-homekit.md) | Raise alarms through a HomeKit sensor | Accepted |
| [0002](0002-alarm-service-and-settings.md) | A separate alarm service and settings saved by heating-web | Accepted |
| [0003](0003-develop-is-the-development-branch.md) | `develop` is the development branch | Accepted |
| [0004](0004-plugin-deploy-by-link-switch.md) | Deploy the plugin by staging a folder and moving the link | Accepted |
| [0005](0005-push-and-tag-need-approval.md) | Every push and tag needs the user's approval | Accepted |
