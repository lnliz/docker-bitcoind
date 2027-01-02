lnliz/bitcoind
=============

[![Build Status]][builds]
[![gh_last_release_svg]][gh_last_release_url]
[![Docker Image Size]][lnd-docker-hub]
[![Docker Pulls Count]][lnd-docker-hub]

[Build Status]: https://github.com/lnliz/docker-bitcoind/workflows/Build%20&%20deploy%20on%20git%20tag%20push/badge.svg
[builds]: https://github.com/lnliz/docker-bitcoind/actions?query=workflow%3A%22Build+%26+deploy+on+git+tag+push%22

[gh_last_release_svg]: https://img.shields.io/github/v/release/lnliz/docker-bitcoind?sort=semver
[gh_last_release_url]: https://github.com/lnliz/docker-bitcoind/releases/latest

[Docker Image Size]: https://img.shields.io/docker/image-size/lnliz/bitcoind.svg
[Docker Pulls Count]: https://img.shields.io/docker/pulls/lnliz/bitcoind.svg?style=flat
[lnd-docker-hub]: https://hub.docker.com/r/lnliz/bitcoind


This repo builds [`bitcoind`] in an [auditable way](https://github.com/lnliz/docker-bitcoind), and packages it into a minimal Docker containers provided for various CPU architectures.

[`bitcoind`]: https://github.com/bitcoin/bitcoin


## Available Versions

### Latest version

* `core-latest` (latest current version of Bitcoin Core)
* `inq-latest` (latest current version of Bitcoin Inquisition)

### Specific version

> **NOTE:** For an always up-to-date list see: https://hub.docker.com/r/lnliz/bitcoind/tags

* `v32.2` (most current)
* `v32.1`
*
* `v31.4` (most current 31.x)
* `v31.3`
* `v31.2`
* `v31.1`
* `v31.0`
*
* `v30.6` (most current 30.x)
* `v30.5`
* `v30.4`
* `v30.3`
* `v30.2` 
*
* `v29.4.inq` ([inquisition](https://github.com/bitcoin-inquisition/bitcoin) - most current)
* `v29.2.inq`
* `v29.1.inq`
*
* `v29.4.knots20260508`
* `v29.3.knots20260508`
* `v29.3.knots20260210`
* `v29.2.knots20251110` 
*
* `v29.5` (most current 29.x)
* `v29.4`
* `v29.3`
* `v29.2`
* `v29.1`
* `v29.0`
*
* `v28.4` (most current 28.x)
* `v28.3`
* `v28.2`
* `v28.1`
* `v28.0`
* 
* `v27.2`


## Local build

Build an image without pushing it to a registry:

```bash
docker build --build-arg BUILD_JOBS=2 -t bitcoind-local:32.2 32.2/
docker run --rm bitcoind-local:32.2 --version
```

`BUILD_JOBS` limits the compile jobs per image. If omitted, the build uses the
available CPU count. Set a lower value when building versions in parallel.


## Usage

### Pull

First pull the image from [Docker Hub]:

```bash
docker pull lnliz/bitcoind:v32.2
```

> **NOTE:** Running above will automatically choose native architecture of your CPU.

[Docker Hub]: https://hub.docker.com/r/lnliz/bitcoind

Or, to pull a specific CPU architecture:

```bash
docker pull lnliz/bitcoind:v32.2-arm64v8
```

#### Start

Create `~/.bitcoin` on the host. The container user (UID 1000) must be able
to write to this directory. If you need custom settings, put them in
[`~/.bitcoin/bitcoin.conf`](https://github.com/bitcoin/bitcoin/blob/master/doc/bitcoin-conf.md).

Create a dedicated Docker network once with `docker network create bitcoin`.
Connect only trusted containers to it.

Both examples use a read-only root filesystem, drop all Linux capabilities,
and prevent processes from gaining privileges. The data directory stays writable.
They publish port `8333` for peers and ports `28332` and `28333` for ZMQ.
ZMQ has no authentication. Remove the two ZMQ mappings if you do not need them.

```bash
docker run --rm --detach \
    --name bitcoind \
    --network bitcoin \
    --read-only \
    --cap-drop=ALL \
    --security-opt=no-new-privileges:true \
    -v ~/.bitcoin:/data/.bitcoin \
    -p 8333:8333 \
    -p 28332:28332 \
    -p 28333:28333 \
    lnliz/bitcoind:v32.2
```

#### RPC and REST

Keep RPC on the container's loopback interface. Use `bitcoin-cli` inside the
container with the default authentication cookie. No host port is needed.

```bash
docker exec bitcoind bitcoin-cli getblockcount
```

If another container needs RPC, use a trusted private network. In `bitcoin.conf`,
set `rpcbind` to the node's address on that network and `rpcallowip` to the
client's IP address. Keep a separate `rpcbind=127.0.0.1` line for local access.
Generate an `rpcauth` entry with Bitcoin Core's [rpcauth.py](https://github.com/bitcoin/bitcoin/blob/master/share/rpcauth/rpcauth.py)
and give the password only to the client. RPC traffic is unencrypted.
Do not expose RPC to untrusted networks.

[REST](https://github.com/bitcoin/bitcoin/blob/master/doc/REST-interface.md)
is off by default. If you set `rest=1`, it uses the RPC port (`8332` on
mainnet) without authentication.


#### Bitcoin Inquisition

You can also use [Bitcoin Inquisition](https://github.com/bitcoin-inquisition/bitcoin) by using different image tag:

```bash
docker pull lnliz/bitcoind:v29.4.inq
```


#### Knots

You can also use [Bitcoin Knots](https://github.com/bitcoinknots/bitcoin) by using different image tag:

```bash
docker pull lnliz/bitcoind:v29.4.knots20260508
```


#### Interact

To issue any commands to a running container, do:

```bash
docker exec -it bitcoind BINARY COMMAND
```

Where:
* `BINARY` is either `bitcoind`, `bitcoin-cli`, `bitcoin-tx`, (or `bitcoin-wallet` on `v0.18+`) and
* `COMMAND` is something you'd normally pass to the binary   

Examples:

```bash
docker exec -it bitcoind bitcoind --help
docker exec -it bitcoind bitcoind --version
docker exec -it bitcoind bitcoin-cli --help
docker exec -it bitcoind bitcoin-cli -getinfo
docker exec -it bitcoind bitcoin-cli getblockcount
```

### Docker Compose
For mainnet, save this as `docker-compose.yml`. Create `./bitcoin` next to
the file and make it writable by UID 1000.

```yaml
services:
  bitcoin:
    container_name: bitcoind
    user: 1000:1000
    image: lnliz/bitcoind:v32.2
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    networks:
      - bitcoin
    volumes:
      - ./bitcoin:/data/.bitcoin
    restart: on-failure
    stop_grace_period: 15m30s
    ports:
      - "8333:8333"
      - "28332:28332"
      - "28333:28333"
networks:
  bitcoin: {}
```


#### Details

* **All builds aim to be maximally auditable.**  After `git tag push`, the entire process is automated, with each step printed, and the code aiming to be easy to follow
* All builds are based on [Alpine]
* Cross-compiled builds are done using our (also auditable) [`qemu`]
* To fit build and complete `make check` test suite, BerkeleyDB is build separately [here]
* Each build produces binaries for: `amd64`, `arm64v8`, and `arm32v7`
* All architectures are aggregated under an easy-to-use [Docker Manifest]
* All [`git-tags`] are [build automatically], and with an [auditable trace]
* Each successful build of a `git tag` pushes result Docker image to [Docker Hub]
* Images pushed to Docker Hub are never deleted (even if `lnd` version gets overridden, previous one is preserved)
* All `final` images are based on Alpine for minimum base size
* All binaries are [`strip`ped]
* Each `git-tag` build is tagged with a unique tag number
* Each _minor_ version is stored in a separate directory (for the ease of backporting patches)


> **NOTE:** ZMQ `block` and `tx` ports are set to `28332` and `28333` respectively. 


#### Troubleshooting

##### Bitcoind isn't starting

Here are some possible reasons why.

###### Permissions for the bitcoin data directory is not correct

The permissions for the bitcoin data direct is assumed to be UID 1000 (first user). 

If you have a different setup, please do the following

```bash
# where ".bitcoin" is the data directory
sudo chown -R 1000.1000 $HOME/.bitcoin
```



> The work here was initially based on [lncm/docker-bitcoind](https://github.com/lncm/docker-bitcoind/), but has diverged since.
