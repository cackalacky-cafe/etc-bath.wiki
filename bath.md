# bath

How `bath` is configured

## Connecting in

`ssh -p32122 bath.cackalacky.cafe`

## Updating system configuration

Edit config:

```shell
doas nvim /etc/nixos/configuration.nix
```

Apply config:

```shell
doas nixos-rebuild switch 
```

## Starting mastodon

Switch to the `barista` user in a way that makes the systemd session manager happy:

```shell
ssh localhost@barista
```

start pods using https://github.com/cackalacky-cafe/docker-glitch-soc

tip: you may want to start a `tmux` session first, as it's gonna take a while:

```shell
cd src/docker-glitch-soc/
podman-compose up
```

NOTE: podman is currently configured to start mastodon in rootless mode. This may cause problems.

## filesystem layout

All data lives here:

```shell
mastodon/es on /mastodon/es type zfs (rw,relatime,xattr,posixacl)
mastodon/public on /mastodon/public type zfs (rw,relatime,xattr,posixacl)
mastodon/postgres on /mastodon/postgres type zfs (rw,relatime,xattr,posixacl)
mastodon/redis on /mastodon/redis type zfs (rw,relatime,xattr,posixacl)
```

The ownership of those folders is weird because we're running podman in rootless mode.

All automation lives in `~barista`.

All changes to `/etc` get committed to this repository every 15 minutes using https://github.com/tstromberg/commit-etc
