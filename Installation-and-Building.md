## Installing from Docker Hub

A Docker image is available on [Docker Hub](https://hub.docker.com/r/evilsocket/legba):

```sh
docker run -it evilsocket/legba -h 
```

## Building from Sources

Building the project from sources requires [Rust to be installed](https://rustup.rs/):

```sh
cargo build --release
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

