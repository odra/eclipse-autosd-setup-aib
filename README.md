# Github AIB Actions

Github action that setups automotive-image-builder to build AutoSD images.

This action will install the follwing upstream tools from an AIB archive:

* `aib`: the main CLI that can be used to build AutoSD images (both container and disk images)
* `air`: a QEMU wrapper script that can be used to run `qcow2` images
* `auto-image-builder`: a bash script that runs `aib` inside a container
* `auto-image-builder-dev`: similar to `auto-image-builder` but it will build images in "development mode" inside a container

The whole archive and its tools will be installed under `/opt/eclipse-autosd/automotive-image-builder-$VERSION`;

The follwing tooling is created as part of this action:

* `/usr/local/bin/aib.sh`: a wrapper script to use AIB inside a container (requires podman).

The usage of `/usr/local/bin/aib.sh` is recommended for most use-cases.

## Upstream Documentation

* https://gitlab.com/CentOS/automotive/src/automotive-image-builder
* https://sigs.centos.org/automotive/latest/getting-started/proc_installing-automotive-image-builder.html

## Usage

```yaml
...
steps:
  - uses: eclipse-autosd/setup-aib
    with:
      release: "1.2.3"
      container_mode: true
  - run: |
       aib.sh ...
```

### Action Inputs

| Input            | Type     | Default   | Required | Purpose                                                       |
|------------------|----------|-----------|----------|---------------------------------------------------------------|
| `release`        | `string` | `"1.3.2"` | No       | AIB version to use. Defaults to latest stable release.        |
| `container_mode` | `bool`   | `true`    | No       | Run extras steps to run AIB inside a container if set to true |

## License

[Apache-2.0](./LICENSE)
