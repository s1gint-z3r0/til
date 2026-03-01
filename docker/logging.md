# cap container logs so they don't eat the disk
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }
Set it globally in /etc/docker/daemon.json too.
