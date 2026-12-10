FROM ubuntu:24.04
LABEL org.opencontainers.image.title="ubuntu-dockerfile-basics"
LABEL org.opencontainers.image.description="Simple Dockerfile instruction demonstration"

RUN echo "hello from RUN instruction 1" \
    && echo "hello from RUN instruction 2"

CMD ["sh", "-c", "echo 'hello from container CMD'"]
