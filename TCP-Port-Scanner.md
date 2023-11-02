TCP connect port scanner.

## Options

| Name | Description |
| ---- | ----------- |
| `--tcp-ports <TCP_PORTS>` |  Range or comma separated values of integer port numbers to scan [default: `1-65535`] |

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