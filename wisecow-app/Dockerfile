FROM ubuntu:20.04

RUN apt-get update && apt-get install -y \
    cowsay \
    fortune-mod \
    netcat \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY wisecow.sh /app/wisecow.sh
RUN chmod +x /app/wisecow.sh

EXPOSE 4499
CMD ["/app/wisecow.sh"]
