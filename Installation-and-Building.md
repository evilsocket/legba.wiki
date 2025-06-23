## Installing with Homebrew

On macOS, you can install legba with:

```sh
brew install legba
```

## Installing from Docker Hub

A Docker image is available on [Docker Hub](https://hub.docker.com/r/evilsocket/legba):

```sh
docker run -it evilsocket/legba -h 
```

When using wordlist files, remember to share them via a docker volume. Moreover you'll want to use the host network in order to reach the target, for instance:

```sh
docker run \
  -v $(pwd):/data \ # shared the current directory as /data inside the container
  --network host \ # docker will use the same network of the host
  -it evilsocket/legba:latest \
  ssh --username root --password /data/your-wordlist.txt --target 192.168.1.1
```

To make your life simple you can also use this [docker-compose](https://github.com/evilsocket/legba/blob/main/docker-compose.yml) file.

## Installing from Crates.io

**THE CRATES.IO BUILD DOES NOT INCLUDE ALL FEATURES BY DEFAULT, IT IS HIGHLY RECOMMENDED TO USE LEGBA VIA DOCKER**

Legba is published as a binary crate on [crates.io](https://crates.io/crates/legba), if you have [Cargo installed](https://rustup.rs/) you can:

```sh
cargo install legba
```

This will compile its sources and install the binary in `$HOME/.cargo/bin/legba`.

## Building from Sources

Building the project from sources requires [Rust to be installed](https://rustup.rs/). After cloning this repository, install `libcrypto-dev` and `libsmbclient-dev` on your host, then you can build the project with:

```sh
cargo build --release --features http_relative_paths
```

The binary will be compiled inside the `./target/release` folder.

## Building the Docker Image

Alternatively it is possible to build a Docker container:

```sh
docker build -t legba .
```

And then run it via:

```sh
docker run legba --help # or any other command line
```

