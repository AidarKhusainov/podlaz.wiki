# Troubleshooting

Start by checking the current state:

```bash
podlaz status
```

## Run diagnostics

Run general diagnostics:

```bash
podlaz doctor
```

For TUN diagnostics:

```bash
podlaz doctor --tun
```

`doctor --tun` requires an active Podlaz TUN session or a saved TUN diagnostic report.

## Check logs

View daemon logs:

```bash
podlaz logs --daemon
```

## Recovery

First inspect recoverable state:

```bash
podlaz recover
```

This command is read-only and does not perform cleanup.

If the reported recovery action is expected, execute it:

```bash
podlaz recover --execute --yes
```

Recovery cleanup is performed by the daemon and skips ambiguous resources.

For detailed command behavior and exit codes, see the [[CLI reference](https://github.com/AidarKhusainov/podlaz/blob/master/docs/cli.md)](https://github.com/AidarKhusainov/podlaz/blob/master/docs/cli.md).