# Heimdall on TOS privacy policy

This policy covers the self-hosted TOS package for Heimdall. The NAS administrator operates the installation and controls its data and backups.

## Data and purpose

Heimdall stores accounts, dashboard links, settings and uploaded icons in the TOS data directory mounted at `/config`. Credentials entered for Enhanced Apps may be stored with their integration settings.

## Sharing and external services

Enhanced Apps contact the service endpoints configured by the operator and may send the configured integration credentials. Opening a shortcut or using a search provider sends the browser to the selected provider with the link or query. Heimdall may also retrieve app definitions and icons from its upstream app catalog.

Installation and updates can contact TOS distribution services and container registries to obtain packages and images. Requests to external services are handled according to the services and locations selected by the operator.

## Retention, access, correction and deletion

Dashboard entries, accounts and settings are kept until edited or removed. Users can view, correct and remove their dashboard entries in Heimdall. Ask the NAS administrator to manage accounts, retained data and backup copies.

To remove an entire instance, stop it and identify the app-owned storage in Docker Manager before deleting it. The NAS administrator should handle retained backups separately and verify the effects of the TOS uninstall options. Contact the NAS administrator to request access, correction or deletion of data held by the instance.

## Security and support

Set a password before sharing the dashboard and restrict access to the NAS port and the data directory. Treat configuration and backups containing integration credentials as sensitive.

For questions about the TOS package, use the repository's issue tracker. Omit private data, credentials and unredacted logs from public reports.
