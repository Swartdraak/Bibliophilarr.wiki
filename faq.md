# Frequently asked questions

<a name="help-i-have-locked-my-self-out"></a>

## I cannot sign in

Confirm that you are on the right instance and use the sign-in method configured for it. An instance using external authentication relies on its reverse proxy or identity provider. If you still cannot sign in, include your installation method, Bibliophilarr version, and authentication method when asking for help. Omit passwords and API keys. [Ask for sign-in help](https://github.com/Swartdraak/Bibliophilarr/discussions).

<a name="i-use-bibliophilarr-on-a-mac-and-it-suddenly-stopped-working-what-happened"></a>

## Bibliophilarr stopped starting on macOS

Check the application log for the startup error. If the error reports a corrupt database, follow the database recovery guidance below. For other startup failures, confirm whether you installed the package for Apple Silicon or Intel and include the error and macOS version in your support request. [Check installation options](https://github.com/Swartdraak/Bibliophilarr/blob/main/README.md#installation). [Collect diagnostic logs](https://github.com/Swartdraak/Bibliophilarr/blob/main/QUICKSTART.md#logging-and-diagnostics).

<a name="i-am-getting-an-error-database-disk-image-is-malformed"></a>

## The database disk image is malformed

Stop Bibliophilarr and preserve a copy of its data directory. If a known-good backup is available and the WebUI opens, use System → Backup → Restore Backup. If the instance cannot start, keep the original data and the backup, then ask for help with the startup log before attempting a recovery. [Collect diagnostic logs](https://github.com/Swartdraak/Bibliophilarr/blob/main/QUICKSTART.md#logging-and-diagnostics). [Ask for troubleshooting help](https://github.com/Swartdraak/Bibliophilarr/discussions).
