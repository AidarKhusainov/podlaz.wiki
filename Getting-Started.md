# Getting Started

This guide uses TUN mode.

## 1. Install Podlaz

Download the `.deb` package for your architecture from the [[latest release](https://github.com/AidarKhusainov/podlaz/releases/latest)](https://github.com/AidarKhusainov/podlaz/releases/latest).

Install the downloaded package:

```bash
sudo apt install ./podlaz_<version>_linux_<arch>.deb
```

Replace `<version>` and `<arch>` with the values from the downloaded filename.

## 2. Import a profile

```bash
podlaz profile import '<share-uri>'
```

List available profiles:

```bash
podlaz profile list
```

## 3. Connect

Use the profile ID shown by `profile list`:

```bash
podlaz connect --mode tun '<profile-id>'
```

## 4. Check status

```bash
podlaz status
```

## 5. Disconnect

```bash
podlaz disconnect
```

For all commands and options, see the [[CLI reference](https://github.com/AidarKhusainov/podlaz/blob/master/docs/cli.md)](https://github.com/AidarKhusainov/podlaz/blob/master/docs/cli.md).