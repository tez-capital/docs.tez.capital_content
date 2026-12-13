---
title: "Back Up and Restore a TezBake Setup"
weight: 18
type: docs
summary: Create a full TezBake archive and restore it on the same or another machine
---

Use TezBake's `pack` and `unpack` commands to move a TezBake setup to a new machine or recover it after reinstalling. This guide covers a full archive and a cross-machine restore.

> **🚨 CRITICAL: Keep Only One Active Instance**
>
> A full archive can contain signer keys. Before restoring it, stop and remove every other instance of the archived apps. Running two bakers with the same keys can cause double baking and slashing. Keep the archive outside the TezBake installation directory so removing an instance does not remove the archive.

> **⚠️ WARNING: Protect the Archive**
>
> A full archive may contain private key material and node data. Store it somewhere persistent and restrict access to it. Do not put it in a public repository or share it in chat.

## Before You Begin

- Install the same TezBake version on the source and target machines. Confirm it with `tezbake version`.
- Choose a persistent destination with enough free space for the archive. Avoid `/tmp`, which may be cleared on reboot.
- Have SSH access ready if you need to transfer the archive to another machine.
- Use a testnet and a disposable test wallet while validating a restore workflow. This guide's test used Bakingnet.

## Create a Full Archive

Run the pack command on the source machine. Replace the example archive path if needed:

```bash
sudo tezbake pack \
  --mode full \
  --output "$HOME/tezbake-full.zip"
```

TezBake stops and restarts the running apps while packing them. The archive is created with elevated permissions; make it readable only by your user so you can transfer it without making it public:

```bash
sudo chown "$(id -un):$(id -gn)" "$HOME/tezbake-full.zip"
chmod 600 "$HOME/tezbake-full.zip"
sha256sum "$HOME/tezbake-full.zip"
```

Save the SHA-256 value for comparison after transfer.

## Prepare the Target

Install the same TezBake version on the target, then run `setup` for the same network and apps included in the archive. For a Bakingnet setup with DAL:

```bash
sudo tezbake setup \
  --with-dal \
  --node-configuration=https://configs.tez.capital/bakingnet.json
```

Every app in the archive must already be installed on the target. `unpack` overlays archived data and configuration onto that setup while keeping the target's app identity and wiring. For a full archive that includes node data, do not bootstrap the target node before restoring.

## Transfer and Verify the Archive

Copy the archive to the target, using your SSH host and username:

```bash
scp "$HOME/tezbake-full.zip" <user>@<target-host>:/home/<user>/
```

On the target, compare its checksum with the value saved on the source:

```bash
sha256sum /home/<user>/tezbake-full.zip
```

Continue only when the values match.

## Stop Other Instances and Restore

Before unpacking, stop and remove every other instance of the apps contained in the archive. For example, on the source machine:

```bash
sudo tezbake stop
sudo tezbake remove --all
```

The removal prompts are intentional. Keep the archive in its persistent location outside the TezBake installation. Do not use `unpack --confirm` to bypass the safeguard unless you have already verified that every other instance is stopped and removed.

On the target, restore the archive:

```bash
sudo tezbake unpack \
  --source /home/<user>/tezbake-full.zip
```

`unpack` stops apps that are running during restoration and starts them again if the restore succeeds. Apps that were already stopped remain stopped. If needed, start them with:

```bash
sudo tezbake start
```

## Verify the Restore

Check the setup with:

```bash
sudo tezbake info
```

Verify that:

- The node reports the expected network and has the archived chain state. It may need time to catch up to the current chain head.
- The signer shows the expected wallet aliases and public addresses from the source.
- The services are started if you expect them to be running.

An error for a baker with no configured baker key, or a DAL health warning when no attester profile is configured, does not by itself mean the archive failed to restore. Check the restored data and wallet identity for this test; do not register or activate a disposable wallet just to clear a status warning.

## Test a Cross-Machine Round Trip

To verify both directions, restore the local archive on the target, then create a new full archive on the target and restore that archive on the original machine. Before each restore, set up the target with the same TezBake version, network, and apps, and stop and remove the other copy as described above.

For example, after the first restore succeeds on the target:

1. Pack a new full archive on the target with `tezbake pack --mode full`.
2. Transfer it back and verify the checksum.
3. Stop and remove the target's TezBake apps.
4. Set up the original machine with the same TezBake version, network, and apps.
5. Unpack the target-created archive on the original machine and verify it with `tezbake info`.

## Validation Record

This procedure was exercised in December 2026 with TezBake `0.24.0-alpha` on Bakingnet. The source was a local Linux host and the target was an Ubuntu Server 24.04.5 VM running under QEMU/KVM. The test used a full archive containing three apps (node, signer, and DAL); the archive was about 1.9 GB and its SHA-256 matched after transfer in both directions. The `backup-test` wallet identity was present after restoration, and the user confirmed the local-to-VM-to-local round trip completed.

The test wallet was a disposable soft wallet and was not configured as a baker key. This validates restoring the archived data and wallet identity; it does not validate active baking or DAL attestation.

---

## Related Guides

* [Bootstrap Node](/tezbake/tutorials/bootstrap-node/) - Bootstrap a node from a snapshot
* [Failover Procedure](/tezbake/tutorials/failover-procedure/) - Safely switch to a backup baker
* [Monitoring Logs and Status](/tezbake/tutorials/monitoring-logs-and-status/) - Check TezBake service status

---

Any questions/comments/concerns? Please contact the Tez Capital team on
[Discord](https://discord.gg/cVGMA4MaNM) or [Telegram](https://t.me/tezcapital)
