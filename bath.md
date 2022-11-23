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

## filesystem layout

All data lives here:

```shell
mastodon/es on /mastodon/es type zfs (rw,relatime,xattr,posixacl)
mastodon/public on /mastodon/public type zfs (rw,relatime,xattr,posixacl)
mastodon/postgres on /mastodon/postgres type zfs (rw,relatime,xattr,posixacl)
mastodon/redis on /mastodon/redis type zfs (rw,relatime,xattr,posixacl)
```

All automation lives in `~barista`.

All changes to `/etc` get committed to this repository every 15 minutes using https://github.com/tstromberg/commit-etc
