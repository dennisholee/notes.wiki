## Mount Local Directory to a Container

Mount local directory to Podman's machine:

```
podman machine init -v {Source Directory}:{Podman Destination Directory}
podman machine start
podman pull ubuntu:latest
podman run -it -v {Podman Destination Directory}:{Contaimer Destination Directory} ubuntu /bin/bash
```
