# System help

Start in System → Status. The health message describes the issue, and System → Wiki → System Administration covers health checks, tasks, backups and logs.

<a name="bad-download-client-settings"></a>
<a name="completed-download-handling-is-disabled"></a>
<a name="download-client-is-disabled"></a>
<a name="download-client-removes-completed-downloads"></a>
<a name="download-clients-are-unavailable-due-to-failures"></a>
<a name="downloads-in-root-folder"></a>
<a name="indexers-are-unavailable-due-to-failures"></a>
<a name="invalid-indexer-download-client-setting"></a>
<a name="jackett-all-endpoint-used"></a>
<a name="no-download-client-is-available"></a>
<a name="no-indexers-available-with-automatic-search-enabled-bibliophilarr-will-not-provide-any-automatic-search-results"></a>
<a name="no-indexers-available-with-interactive-search-enabled"></a>
<a name="no-indexers-available-with-rss-sync-enabled-bibliophilarr-will-not-grab-new-releases-automatically"></a>
<a name="unable-to-communicate-with-download-client"></a>

## Download clients and indexers

Open Settings → Download Clients or Settings → Indexers and use Test. For completed downloads, confirm the client does not remove jobs before import and that Bibliophilarr can read the completed path. See the Download Clients and Indexers topics under System → Wiki.

<a name="author-mount-ro"></a>
<a name="bad-remote-path-mapping"></a>
<a name="calibre-root-does-not-match"></a>
<a name="cannot-install-update-because-startup-folder-is-not-writable-by-the-user"></a>
<a name="cannot-install-update-because-ui-folder-is-not-writable-by-the-user"></a>
<a name="cannot-write-recycle-bin"></a>
<a name="docker-bad-remote-path-mapping"></a>
<a name="import-list-missing-root-folder"></a>
<a name="missing-root-folder"></a>
<a name="permissions-error"></a>
<a name="remote-path-file-removed"></a>
<a name="remote-path-import-failed"></a>

## Root folders, paths and permissions

Verify that the application account can access the root folders and that the paths exist inside the container if applicable. Configure Remote Path Mappings when the download client reports a different path. See the Media Management topic under System → Wiki.

<a name="import-lists-are-unavailable-due-to-failures"></a>
<a name="import_list_missing_root_folder"></a>
<a name="notifications-are-unavailable-due-to-failures"></a>

## Import lists and notifications

Use Test on the relevant Settings → Import Lists or Settings → Connect entry. Check the provider URL, credentials and connectivity before running the workflow again.

<a name="branch-is-not-a-valid-release-branch"></a>
<a name="new-update-is-available"></a>
<a name="package-maintainer-message"></a>
<a name="updating-will-not-be-possible-to-prevent-deleting-appdata-on-update"></a>

## Updates and application data

Use the release channel that matches your installation method. Keep your application data separate from the executable directory and retain a backup before upgrading. [Read the update instructions](https://github.com/Swartdraak/Bibliophilarr/blob/main/README.md#updates) for your installation. [See current development guidance for update discovery and recovery](https://github.com/Swartdraak/Bibliophilarr/blob/develop/wiki/Updates-and-Branches.md).

<a name="invalid-api-key"></a>
<a name="metadata-provider-api-keys"></a>
<a name="proxy-failed-resolve-ip"></a>
<a name="proxy-failed-test"></a>
<a name="system-time-off"></a>

## Authentication, metadata, network and time

For credential and provider warnings, verify the configured values and connections from the running instance. If the system-time check fails, verify the clock on the host. Use System → Status for the full warning. [Read the metadata provider runbook](https://github.com/Swartdraak/Bibliophilarr/blob/main/docs/operations/METADATA_PROVIDER_RUNBOOK.md).

## Diagnostic logs

Review the complete message under System → Status and use System → Log Files to collect the corresponding errors. [Collect diagnostic logs](https://github.com/Swartdraak/Bibliophilarr/blob/main/QUICKSTART.md#logging-and-diagnostics).
