# How to Select Ubuntu Release Version for WSL

This guide explains how to select and install a specific Ubuntu release version for Windows Subsystem for Linux (WSL).

## Prerequisites

- Windows 10 version 2004 and higher (build 19041 and higher) or Windows 11
- WSL installed (run `wsl --install` in PowerShell or Command Prompt if not installed)
- Administrator privileges (for some operations)

## Available Ubuntu Versions

WSL supports multiple Ubuntu versions including:
- Ubuntu 24.04 LTS (Noble Numbat)
- Ubuntu 22.04 LTS (Jammy Jellyfish)
- Ubuntu 20.04 LTS (Focal Fossa)
- Ubuntu 18.04 LTS (Bionic Beaver)
- And other versions available in the Microsoft Store

## Method 1: Using wsl --install Command

### Install a Specific Ubuntu Version

To install a specific Ubuntu version, use the `-d` (distribution) flag with the version name:

```powershell
# Install Ubuntu 24.04 LTS
wsl --install -d Ubuntu-24.04

# Install Ubuntu 22.04 LTS
wsl --install -d Ubuntu-22.04

# Install Ubuntu 20.04 LTS
wsl --install -d Ubuntu-20.04

# Install Ubuntu 18.04 LTS
wsl --install -d Ubuntu-18.04
```

### List Available Ubuntu Versions

To see all available Ubuntu versions:

```powershell
wsl --list --online
# or
wsl -l -o
```

This will display all distributions available for installation from the Microsoft Store.

## Method 2: Using Microsoft Store

1. Open **Microsoft Store** from the Start menu
2. Search for "Ubuntu"
3. Select the desired Ubuntu version (e.g., "Ubuntu 24.04 LTS")
4. Click **Get** or **Install**
5. Once installed, launch Ubuntu from the Start menu or run `wsl -d Ubuntu-24.04`

## Method 3: Using wsl --install with Custom Parameters

You can also specify additional parameters during installation:

```powershell
# Install Ubuntu 24.04 and set it as default
wsl --install -d Ubuntu-24.04 --set-as-default

# Install Ubuntu 22.04 with a specific username
wsl --install -d Ubuntu-22.04 --username myuser
```

## Managing Installed Ubuntu Versions

### List Installed Distributions

To see all installed Ubuntu versions:

```powershell
wsl --list --verbose
# or
wsl -l -v
```

### Set Default Ubuntu Version

To set a specific Ubuntu version as the default:

```powershell
wsl --set-default Ubuntu-24.04
```

### Uninstall an Ubuntu Version

To remove a specific Ubuntu version:

```powershell
# Uninstall Ubuntu 20.04
wsl --unregister Ubuntu-20.04
```

> **Warning:** This will delete all data in that distribution. Make sure to backup important data before uninstalling.

### Update Ubuntu Version

To update an installed Ubuntu distribution:

```powershell
# Update all installed distributions
wsl --update

# Update a specific distribution
wsl -d Ubuntu-22.04 --update
```

## Migrating Between Ubuntu Versions

If you want to migrate from one Ubuntu version to another while preserving data:

1. **Export the current distribution:**
   ```powershell
   wsl --export Ubuntu-20.04 ubuntu-backup.tar
   ```

2. **Install the new Ubuntu version:**
   ```powershell
   wsl --install -d Ubuntu-24.04
   ```

3. **Import the backup to the new version:**
   ```powershell
   wsl --import Ubuntu-24.04- migrated C:\Users\YourUser\ubuntu-backup.tar --version 2
   ```

4. **Set the new version as default (optional):**
   ```powershell
   wsl --set-default Ubuntu-24.04-migrated
   ```

## Configuring Ubuntu Version-Specific Settings

You can configure version-specific settings in the `%USERPROFILE%\.wslconfig` file:

```ini
[wsl2]
# Set default version for all distributions
version=2

# Memory limits
memory=4GB

# Number of processors
processors=2
```

For distribution-specific settings, use the `/etc/wsl.conf` file inside each Ubuntu distribution:

```bash
# Inside Ubuntu distribution
sudo nano /etc/wsl.conf
```

Example `/etc/wsl.conf`:

```ini
[boot]
systemd=true

[user]
default=yourusername

[automount]
enabled=true
options="metadata,uid=1000,gid=1000"
```

## Troubleshooting

### Issue: Specific Ubuntu version not showing in --list --online

**Solution:**
- Ensure you have the latest Windows updates installed
- Check your internet connection
- Try refreshing the Microsoft Store cache: `wsreset.exe`

### Issue: Installation fails for a specific version

**Solution:**
- Try installing a different version first to verify WSL is working
- Check available disk space
- Run Windows Store Apps troubleshooter
- Try installing directly from Microsoft Store

### Issue: Cannot switch between Ubuntu versions

**Solution:**
- Ensure you're using the correct distribution name: `wsl -l -v`
- Verify the distribution is not currently running: `wsl --shutdown`
- Try setting as default again: `wsl --set-default Ubuntu-24.04`

## Best Practices

1. **Use LTS versions** for production workloads (24.04, 22.04, 20.04)
2. **Keep distributions updated** regularly with `wsl --update`
3. **Backup important data** before major version changes
4. **Use version 2** for all distributions (recommended)
5. **Set appropriate resource limits** in `.wslconfig` for optimal performance

## Additional Resources

- [WSL Documentation](https://learn.microsoft.com/windows/wsl/)
- [Ubuntu on WSL](https://learn.microsoft.com/windows/wsl/install-ubuntu)
- [WSL Configuration](https://learn.microsoft.com/windows/wsl/wsl-config)
- [WSL Command Reference](https://learn.microsoft.com/windows/wsl/reference)

## Related Topics

- [Building WSL](dev-loop.md)
- [WSL Technical Documentation](technical-documentation/index.md)
- [Debugging WSL](debugging.md)
