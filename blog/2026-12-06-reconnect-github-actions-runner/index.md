---
slug: reconnect-github-actions-runner
title: "Reconnect a GitHub Actions runner after it was removed from your GitHub account"
authors: [stesee]
tags: [github actions, self-hosted runner, linux, systemd]
---

A self-hosted runner that has been switched off for a while does not come back by itself. Starting it again prints `Connected to GitHub` and then gives up, because GitHub has already deleted its registration. Restarting does not help. This post shows how to register the runner again with a fresh token and run it as a service, so it starts with the machine.

<!-- truncate -->

## The error

From the runner directory:

```text
~/actions-runner$ ./run.sh

√ Connected to GitHub

Failed to create a session. The runner registration has been deleted from the server, please re-configure. Runner registrations are automatically deleted for runners that have not connected to the service recently.
Runner listener exit with terminated error, stop the service, no retry needed.
Exiting runner...
```

The message is accurate. GitHub [removes self-hosted runners automatically](https://docs.github.com/actions/hosting-your-own-runners/managing-self-hosted-runners/removing-self-hosted-runners) when they have not connected for more than 14 days (ephemeral runners: more than 1 day). The files in `~/actions-runner` still describe a runner that no longer exists on the server side, so the only way back is a new registration.

All commands below run in the runner directory (`~/actions-runner`).

## Step 1: clean up the stale local registration

If the runner was installed as a service, stop and uninstall that service first:

```bash
sudo ./svc.sh stop
sudo ./svc.sh uninstall
```

The usual way to unregister is `./config.sh remove`, but it asks for a removal token, and GitHub has nothing left to remove. Delete the stale registration file instead:

```bash
rm -f .runner
```

If `./config.sh` still reports that the runner is already configured, a stale service marker is left over. Only after you have confirmed that the service is uninstalled, remove it as well:

```bash
rm -f .service
```

## Step 2: get a new registration token

In GitHub, open **Settings → Actions → Runners → New self-hosted runner** of the repository or organization the runner belongs to. The page shows the URL and a temporary registration token.

Use that new token. Old tokens do not work any more, and the new one should not be shared or committed anywhere - it is valid for about an hour and lets anyone register a runner.

## Step 3: configure the runner

Run the configure command that GitHub displays. It looks like this:

```bash
./config.sh --url https://github.com/OWNER/REPO --token YOUR_NEW_TOKEN
```

For an organization runner the URL is the organization's, `https://github.com/OWNER`.

Run this as the account that should own and run the runner, not with `sudo`. The config script refuses to run as root anyway, and the service installed in the next step runs as the user who configured the runner.

## Step 4: install and start the service

```bash
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

On Linux, `svc.sh` creates a `systemd` unit for the runner and enables it, so the runner [starts automatically when the machine boots](https://docs.github.com/actions/hosting-your-own-runners/managing-self-hosted-runners/configuring-the-self-hosted-runner-application-as-a-service). `status` should report the unit as `active (running)`, and the runner shows up as **Idle** on the Runners page in GitHub.

## Keep it from happening again

The registration is only deleted when the runner stays offline for two weeks. A runner that runs as a service on a machine that is switched on now and then keeps its registration. For a machine that is off for longer periods, expect to repeat steps 2 to 4 when it comes back.

For questions or feedback, contact us at [Codeuctivity@gmail.com](mailto:Codeuctivity@gmail.com).
