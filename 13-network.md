# 13 Network Features

Apps in the zabuton series are local-first: they keep the user's data on the user's machine and work without a connection. A feature that uses the network is allowed when it is worth it and meets every rule in this chapter. Security is a requirement of such a feature, not something to add later.

These rules are for the features themselves. An app that has no network feature does not change by adopting them.

## Two kinds of network features

- **Outgoing requests**: the app calls a service, such as the update check calling GitHub
- **Incoming connections**: the app accepts connections from other devices, such as the user's phone or another PC, to let them reach its library

Opening a link in the user's browser is neither. The browser makes that request, not the app, so these rules do not apply to it.

## Rules for every network feature

These apply to both kinds unless a rule says otherwise.

1. **Off by default.** A network feature does nothing until the user turns it on, and turning it off stops it at once. The one exception is described in [The update check](#the-update-check)
2. **Say what talks to what.** The setting that turns the feature on and the app's privacy policy state who the app talks to and what data crosses
3. **User data goes only where the user sends it.** It never goes to the zabuton project or any third party. An outgoing request sends no file names, paths, tags, search queries, history or anything derived from them. A feature that accepts connections sends only to devices the user paired, and only what the user shared. No telemetry, analytics or usage reporting, in any feature
4. **The renderer stays off the network.** The main process makes and accepts connections. The renderer's Content Security Policy is never widened for a network feature: `connect-src`, `img-src` and `media-src` reach no further than the app itself and, where the app already has one, its local server on `127.0.0.1`. Media from another device must be relayed by the main process through that local server
5. **What arrives from the network is untrusted input.** In an Electron app, a single XSS in the renderer can reach the IPC that reads and edits local files. Validate a response or a request before it reaches the renderer or the database, and describe the threat model in the issue that proposes the feature
6. **An offline alternative comes first.** When a local approach meets the same need, such as reading a sidecar file next to the media instead of querying an online service, use it

## Accepting connections from other devices

A feature that accepts connections follows all the rules above and these as well. An app with such a feature can play both roles: the *host* that shares its library and the *accessing side* that opens another app's library. The roles are per connection, not per app.

1. **Opt in per thing shared.** The host chooses what to share, such as which workspaces. Nothing is shared by default
2. **Narrowest reach first.** Listen on private addresses and Tailscale's ranges (`100.64.0.0/10` and `fd7a:115c:a1e0::/48`) only. Listening on public addresses needs a separate, explicit opt-in that warns about the risk
3. **Pairing is a one-way grant.** Pairing device B on host A lets B read A, never A read B. Pairing grants reading. An app may also let paired devices make edits, but only the ones its settings and privacy policy name. Each paired device has its own credential. The host lists the devices it granted and can revoke each one; the list of hosts a device accesses is kept apart from it
4. **Authenticate every request; encrypt by default.** The one exception is plain HTTP on a private LAN, allowed only after the user turns it on with a warning that others on the same network could read the credential and the content. It is never allowed on public addresses
5. **Reachability is visible.** Listen on a fixed port the user can change, so it can be allowed in a firewall. The settings show the addresses and port the app listens on and when each device last connected. A pairing code carries every address the app listens on
6. **Send only what the other device needs.** Responses carry no absolute paths of the host, no settings, nothing from a workspace that is not shared, and nothing the app itself reads from another device (no re-sharing)

## The update check

The update check described in [09 Release and Update Checks](09-release-and-update.md) is the one exception to rule 1 of [Rules for every network feature](#rules-for-every-network-feature), and this chapter sets its limits: it is on by default (`autoCheck` starts as `true`) so that users learn about new releases, including security fixes, without having to look. The request carries nothing but the app name and version (`User-Agent: <app>/<version>`), and the check can be turned off in the settings.

The exception covers the update check only. A new feature does not become on by default by pointing at it.
