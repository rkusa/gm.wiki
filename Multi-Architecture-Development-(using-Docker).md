Configure binfmt-support on Docker host (only required once)

    docker run --rm --privileged multiarch/qemu-user-static:register --reset

...