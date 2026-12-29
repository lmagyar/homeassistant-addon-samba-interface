# Changelog

## vNext (forked)

- Update samba to v4.23.15-r0
- Refactor finish scripts
- Update App base image to v22
- Bump Alpine to v3.25

## 12.11.0.1 (forked)

- Update App base image to v21.1.1
- Remove hardcoded service names, use argument value from s6
- Use a 5s startup healthcheck interval
- Merge changes from upstream
  - Pass the password to smbpasswd with printf
  - Keep the container exit code at 0 when nmbd or wsdd get SIGTERM
  - Pass the interface list to jq as a variable
  - Shorten the enabled_shares label and tidy DOCS.md
  - Show timestamps in app logs by default

## 12.10.0.2 (forked)

- Update App base image to v21.0.8
- Properly handle failure during service startup

## 12.10.0.1 (forked)

- Update App base image to v21.0.1
- Graceful shutdown on SIGTERM caused by manual app stop

## 12.10.0

- Rename the `addons` and `addon_configs` shares to `local_apps` and `app_configs` to match Home Assistant's app terminology. Existing `enabled_shares` configurations are migrated automatically on start (extending the lower-case normalization added in 12.8.1).
- Both the new (`local_apps`/`app_configs`) and legacy (`addons`/`addon_configs`) share names stay exposed, so existing SMB connections keep working while you move to the new names.
- Log a warning when a client connects to a deprecated `addons`/`addon_configs` share, indicating which new share to switch to.
- Exit cleanly with code 0 on shutdown instead of 143, so the Supervisor no longer warns about the add-on not handling `SIGTERM`.
- Migrate to the new `local_apps` and `all_app_configs` folder mappings introduced in Home Assistant Supervisor.
- ~Update base image to 3.24-2026.06.1~ (forked version uses hassio-addons base images)

## 12.9.0

- Add configuration option to disable WSDD. When disabled, the wsdd service is
  not started and the host is no longer advertised for automatic discovery.
  Shares remain reachable by hostname or IP address.

## 12.8.1

- Normalize stored `enabled_shares` values to lower case at startup. Values
  were already handled case-insensitively at runtime; this persists the
  canonical form in preparation for a stricter schema in a future release.

## 12.8.0

- Add configuration option to disable NetBIOS. When disabled, the nmbd service is not started and only port 445 is allowed (port 139 is blocked.)

## 12.7.1.0 (forked)

- Merge upstream changes

## 12.7.1

- Enabled kernel oplocks in smb.conf to ensure changes made to files on disk are available immediately via SMBD. This covers all shares except backup, and media as the contents shouldn't be changed by the server once they're written in those shares.

## 12.7.0.1 (forked)

- Update samba to v4.23.8-r0
- Update App base image to v21.0.0 (Update Alpine base image to v3.24.0)

## 12.7.0

- Add Windows automatic discovery support with WSDD

## 12.6.1.1 (forked)

- Update samba to v4.22.8-r0
- Update App base image to v20
- Remove deprecated codenotary fields

## 12.6.1

- Support spaces in configurable username

## 12.6.0

- Do initial healthcheck after 3s to speedup startup
- ~Update base image to Alpine 3.23 (base image tag 3.23-2026.02.0)~ (forked version uses hassio-addons base images)
- Drop builds of unsupported architectures

## 12.5.4.2 (forked)

- Fix for app base image and bashio log changes, causing healthcheck messages to be not logged

## 12.5.4.1 (forked)

- Update App base image to v18.2.1

## 12.5.4

- Fix invalid inverted commas in server signing parameter

## 12.5.3

- Add option for setting server signing parameter

## 12.5.2.1 (forked)

- Update Samba to v4.21.4-r4
- For localhost bind to "lo" and not to "127.0.0.1"
- Update App base image to v18.0.0 (Update Alpine base image to v3.22.0)

## 12.5.2

- Avoid binding to disabled network interfaces

## 12.5.1.1 (forked)

- Update App base image to v17.2.4

## 12.5.1

- Add configurations option to disable Apple devices interoperability. Disabling this setting might be required for file systems that do not support extended attributes such as exFAT.

## 12.5.0

- ~Add the ability to enable and disable trying to become a local master browser on a subnet~ (already implemented in the forked version)

## 12.4.0.1 (forked)

- Make "local master" configurable
- Configure log format for the app to be compatible with Samba's format
- Update App base image to v17.2.1

## 12.4.0.0 (forked)

- Merge upstream changes

## 12.4.0

- Add the ability to enable and disable specific shares, improving user control over folder access

## 12.3.3.1 (forked)

- Update App base image to v17.1.0

## 12.3.3

- Enable Samba configurations to improve interoperability with Apple devices

## 12.3.2.3 (forked)

- Update Samba to v4.20.6-r1
- Update App base image to v17.0.2 (Update Alpine base image to v3.21.0)

## 12.3.2.2 (forked)

- Update Samba to v4.19.9-r0
- Log HEALTHCHECK status and errors
- Update App base image to v16.3.6

## 12.3.2.1 (forked)

- Update App base image to v16.2.0

## 12.3.2

- Suppress benign idmap logged error

## 12.3.1.2 (forked)

- Update Samba to v4.19.6-r0
- Update App base image to v16.0.0 (Update Alpine base image to v3.20.0)

## 12.3.1.1 (forked)

- Update App base image to v15.0.7

## 12.3.1

- Handle passwords with backslash correctly

## 12.3.0.1 (forked)

- Update Samba to v4.18.9-r0
- Update App base image to v15.0.6 (Update Alpine base image to v3.19.1)

## 12.3.0

- Upgrade Alpine Linux to 3.19

## 12.2.0.0 (forked)

- Revert: Make Samba log level configurable
- Merge upstream changes

## 12.2.0

- Decrease Samba log level

## 12.1.0.0 (forked)

_No functional changes, just got the versioning in sync with the original app._

## 12.1.0

- Use the new Home Assistant folder for the `config` share
- Add support for accessing public app configurations

## 12.0.0

- Temporary remove access to app config shares, until Supervisor 2023.11.2 has been rolled out stable
- Revert `config` share name change to avoid user facing change
- Adjust location of Home Assistant config to match latest dev/beta Supervisor
- ~Migrate app layout to S6 Overlay~ (forked version already migrated it's layout)

## 11.0.0.2 (forked)

***BREAKING CHANGES:***
- The `homeassistant` share has been renamed BACK to `config` (this will be the final name in the original app also)

  ***Note:*** This fork doesn't drop temporarily the access to the `addon_configs` share until the new Supervisor release is out

Nonbreaking changes:
- Update App base image to v14.3.2

## 11.0.0.1 (forked)

***BREAKING CHANGES:***
- Drop support for armhf & i386
- In case of an empty list (`interfaces: []`, this is the default) Samba will run on localhost (127.0.0.1) only, and not on all interfaces. If you previously used the default settings, please list interfaces explicitly. This is due to the changes from the original app: localhost by default is added to the interfaces list (to support HEALTHCHECK), so we can't use Samba's default behaviour to run on all interfaces in case of an empty list (there is no empty list from now on).
- Merge changes from original app
  - The `config` share has been renamed to `homeassistant`
  - The `addon_configs` share has been added to access public app configurations

Nonbreaking changes:
- Update Samba to v4.18.8-r0
- Update App base image to v14.3.1

## 11.0.0

- The `config` share has been renamed to `homeassistant` to match upstream changes.
- Add support for accessing public app configurations
- ~~Update to Alpine 3.18~~ (forked version already runs on Alpine 3.18)
- Adds HEALTHCHECK support

## 10.0.2.3 (forked)

- Update Samba to v4.18.5-r0
- Update App base image to v14.1.0 (Update Alpine base image to v3.18.3)
- Remove workaround for LOG_LEVEL environment variable superfluous newline character

## 10.0.2.2 (forked)

- Workaround for LOG_LEVEL environment variable superfluous newline character

## 10.0.2.1 (forked)

- Update Samba to v4.18.4-r0
- Update App base image to v14.0.2
- Sign app with Sigstore Cosign

## 10.0.2.0 (forked)

- Merge upstream changes

## 10.0.2

- Enable IPv6 ULA and IPv4 link-local addresses by default

## 10.0.1.1 (forked)

- Update Samba to v4.18.2-r0
- Update App base image to v14 (Update Alpine base image to v3.18.0)

## 10.0.1.0 (forked)

- Make Samba log level configurable
- In case of empty interface list use only notice log level, not warning
- Migrate app layout to S6 Overlay
- Update App base image to v13.2.2

## 10.0.1

- ~~Update to Alpine 3.17~~ (forked version already runs on Alpine 3.17)

## 10.0.0.3 (forked)

- Bump base image to 2023.02.0

## 10.0.0.2 (forked)

- Bump base image to 2022.11.0

## 10.0.0.1 (forked)

- Bump base image to 2022.09.0

## 10.0.0.0 (forked)

- Merge upstream changes

## 10.0.0

BREAKING CHANGE: Don't mangle filenames

By default, Samba mangles filenames with special characters to ensure
compatibility with really old versions of Windows which have a very limited
charset for filenames. The app no longer does this as modern operating
systems do not have these restrictions.

- Don't mangle filenames (fixes #2541)
- Upgrade Alpine Linux to 3.16

## 9.7.0.0 (forked)

- Merge upstream changes

## 9.7.0

- Upgrade Alpine Linux to 3.15
- Sign app with Codenotary Community Attestation Service (CAS)

## 9.6.1.7 (forked)

- Add by default an empty list to the `interfaces:` configuration option, will run on all interfaces by default
- In case of an empty list specified, list possible interface values as warning in the log

## 9.6.1.6 (forked)

- Merges final error message from official v9.6.1, not as merged in v9.6.1.5

## 9.6.1.5 (forked)

- Merges final bugfix from official v9.6.1, not as merged in v9.6.1.4

## 9.6.1.4 (forked)

- Better log messages for corner cases

## 9.6.1

- Remove lo from interface list
- Exit with error if there are no supported interfaces to run Samba on
- ~~Run on all supported interfaces plus the default interface if it is not part of the supported interfaces list~~

## 9.6.0.3 (forked)

- Fix ShellCheck errors

## 9.6.0.2 (forked)

- Restore optional interfaces list, by default run on all supported interfaces

## 9.6.0.1 (forked)

- Run on all supported interfaces, no config available

## 9.6.0.0 (forked)

- Extend required interface option to optional interfaces list
- Restore interface options

## 9.6.0

- Run on all supported interfaces

## 9.5.1

- Add `hassio_api` to app configuration

## 9.5.0

- Remove interface options in favor of network

## 9.4.0

- Upgrade Alpine Linux to 3.13
- Rewrite configuration generation code

## 9.3.1

- Update options schema for passwords

## 9.3.0

- Support new media folder
- Update Samba to 4.12.6
- Upgrade Alpine Linux to 3.12

## 9.2.0

- Pin base image version
- Rewrite app onto S6 Overlay
- Use default configuration location
- Add support for running in compatibility mode (SMB1/NT1)
- Add dummy files to reduce number of errors/warnings in log output

## 9.1.0

- Allow IPv6 link-local hosts by default, consistent with IPv4

## 9.0.0

- New option `veto_files` to limit writing of specified files to the share

## 8.3.0

- Fixes a bug in warning log message, causing start failure
- Minor code cleanups

## 8.2.0

- Update from bash to bashio

## 8.1.0

- Update Samba to version 4.8.8

## 8.0.0

- Fix access to /backup
