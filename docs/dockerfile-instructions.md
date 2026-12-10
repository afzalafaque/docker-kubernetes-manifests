# Dockerfile instructions

A Dockerfile is a text file containing instructions used by `docker build` to create an image. The training handout introduces these instructions:

| Instruction | Purpose | Example |
|---|---|---|
| `FROM` | Select a base image | `FROM ubuntu:24.04` |
| `RUN` | Execute a command while building the image | `RUN apt-get update` |
| `CMD` | Default command/arguments when a container starts | `CMD ["python", "app.py"]` |
| `COPY` | Copy files from the build context into the image | `COPY app.py /app/` |
| `ADD` | Copy files; also has archive/URL behavior | Prefer `COPY` for ordinary local files |
| `WORKDIR` | Set the working directory | `WORKDIR /app` |
| `EXPOSE` | Document the container listening port | `EXPOSE 8080` |
| `ENTRYPOINT` | Define the main executable | `ENTRYPOINT ["java", "-jar", "app.jar"]` |
| `LABEL` | Add image metadata | `LABEL maintainer="Afzal Afaque"` |

`MAINTAINER` appears in older tutorials but is deprecated; use `LABEL` for image metadata.

## CMD versus ENTRYPOINT

- `CMD` supplies a default command or default arguments. It can be replaced by arguments supplied to `docker run`.
- `ENTRYPOINT` defines the main executable. Runtime arguments are normally passed to that executable rather than replacing it.
- They can be combined: `ENTRYPOINT` defines the executable and `CMD` supplies default arguments.

## Build and run

Run from the directory containing the Dockerfile:

```bash
docker build -t my-image:dev .
docker image ls
docker run --rm my-image:dev
```

The final `.` is the build context. Only files inside the build context can be copied by `COPY`/`ADD`.
