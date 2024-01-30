TCP connect port scanner with http banner grabbing capabilities.

## Options

| Name | Description |
| ---- | ----------- |
| `--tcp-ports <TCP_PORTS>` |  Range or comma separated values of integer port numbers to scan [default: `1-65535`] |
| `--tcp-ports-no-banners` |  Do not attempt banner grabbing |
| `--tcp-ports-banner-timeout <TCP_PORTS_BANNER_TIMEOUT>` |  Timeout in seconds for banner grabbing [default: `1000`] |
| `--tcp-ports-http <TCP_PORTS_HTTP>` | Comma separated list of ports for HTTP grabbing [default: `"80, 8080, 8081, 8888"`] |
| `--tcp-ports-https <TCP_PORTS_HTTPS>` | Comma separated list of ports for HTTPS grabbing [default: `"443, 8443"`] |
| `--tcp-ports-http-headers <TCP_PORTS_HTTP_HEADERS>` | Comma separated list lowercase header names for HTTP/HTTPS grabbing [default: `"server, x-powered-by, location"`] |

## Examples

Scan all TCP ports with a 300ms timeout:

```sh
legba tcp.ports \
    --target something.com \
    --timeout 300 
```

Scan a custom range of ports with a 300ms timeout:

```sh
legba tcp.ports \
    --target something.com \
    --tcp-ports '80-10000' \
    --timeout 300 
```

Scan a custom list of ports with a 300ms timeout:

```sh
legba tcp.ports \
    --target something.com \
    --tcp-ports '21, 22, 80, 443, 8080' \
    --timeout 300 
```