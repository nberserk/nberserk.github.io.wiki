# Bash

## function
```bash

function clear_proxy {
    unset http_proxy
    unset https_proxy
}
function func {
    echo $1
}
func hello

```
