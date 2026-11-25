# vim:set ft=dockerfile:
# https://www.docker.com/blog/containerized-python-development-part-1/
# https://pythonspeed.com/articles/multi-stage-docker-python/

# https://www.youtube.com/watch?v=tc713anE3UY Python Docker Image 80% Smaller
# https://github.com/ArjanCodes/examples/blob/main/2025/efficient-python-dockerfile/Dockerfile.10_final

# https://hub.docker.com/r/astbss/python/tags

# docker build -f Dockerfile.python.3.13 -t astbss/python:3.13.13 .
# docker tag astbss/python:3.13.13 astbss/python:latest
# docker tag astbss/python:3.13.13 astbss/python:3.13

# docker login --username=astbss
# docker push astbss/python:3.13.13
# docker push astbss/python:3.13
# docker push astbss/python:latest


# docker images
# docker pull astbss/python:3.13
# docker run -it --rm astbss/python:3.13 bash
# docker ps -a
# docker container prune --force

# Get sha256 using docker inspect RepoDigests: docker inspect
# docker run -v /app/my-app:/app -it  --rm --entrypoint "/bin/bash" astbss/python:3.13
# docker run -v /home/are:/app -it --rm astbss/python:3.13 bash

# https://hub.docker.com/_/python

# FROM debian:stretch-slim

# 3.13.13: digest: sha256:56322498fc6a77a8ffe9f4f74c83db33879451772557cea1b6d1b691e89b145f size: 856

# set base image (host OS)
FROM python:3.13-slim-bookworm AS builder

# ENV PATH=/root/.local:$PATH
ENV PATH=/root/.local:/root/.local/bin:$PATH

# FreeTDS is required for pymssql
RUN apt-get update \
    && apt-get --no-install-recommends --no-install-suggests --yes --quiet install \
    git nano wget curl net-tools iproute2 iputils-ping openssh-client vim zip unzip \
    gcc python3-dev libpq-dev libssl-dev libkrb5-dev freetds-dev gss-ntlmssp g++ unixodbc-dev \
    && apt-get clean && apt-get --yes --quiet autoremove --purge \
    && rm -rf  /var/lib/apt/lists/* /tmp/* /var/tmp/* \
            /usr/share/doc/* /usr/share/groff/* /usr/share/info/* /usr/share/linda/* \
            /usr/share/lintian/* /usr/share/locale/* /usr/share/man/*

# Install dependencies
COPY requirements.txt /requirements.txt

# pip install --upgrade pip \
# install dependencies to the local user directory (eg. /root/.local)
RUN python -m pip install --upgrade pip \
  && pip install --user -r requirements.txt



# second unnamed stage
FROM python:3.13-slim-bookworm
WORKDIR /code

LABEL maintainer="are@astbss.com"
ENV DEBIAN_FRONTEND=noninteractive

# At the moment, setting "LANG=C" on a Linux system *fundamentally breaks Python 3*, and that's not OK.
ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8

# copy only the dependencies installation from the 1st stage image
# libltdl7 + krb5 (below) are the runtime libs mssql-python's bundled ODBC driver loads;
# without them connect() fails with "Failed to load the driver".
COPY --from=builder /root/.local /root/.local

RUN apt-get update \
    && apt-get --no-install-recommends --no-install-suggests --yes --quiet install \
    git nano wget vim zip unzip libpq-dev build-essential  \
    libltdl7 libkrb5-3 libgssapi-krb5-2 \
    && apt-get clean && apt-get --yes --quiet autoremove --purge \
    && ln /root/.local/bin/gunicorn /usr/local/bin/gunicorn \
    && rm -rf  /var/lib/apt/lists/* /tmp/* /var/tmp/* \
            /usr/share/doc/* /usr/share/groff/* /usr/share/info/* /usr/share/linda/* \
            /usr/share/lintian/* /usr/share/locale/* /usr/share/man/*

RUN python -m pip install --upgrade pip

# docker run -it --rm astbss/python:3.13 bash
# docker images
# if this is called "PIP_VERSION", pip explodes with "ValueError: invalid truth value '<VERSION>'"
ENV PYTHON_PIP_VERSION=26.1.1
ENV PYTHON_VERSION=3.13
# ENV PYTHONPATH=/usr/local/lib/python3.7/site-packages:/usr/local/lib/python3.7
ENV TZ="Europe/Oslo"

# update PATH environment variable
ENV PATH=/root/.local:/root/.local/bin:$PATH

WORKDIR /app

# ENTRYPOINT ["/bin/bash", "/app/gunicorn.sh"]
# ENTRYPOINT ["/bin/bash"]

# EXPOSE 8088
# CMD ["gunicorn", "-w 4", "main:app"]

# CMD ["bash"]
# CMD ["/bin/bash", "-c", "trap : TERM INT; sleep infinity & wait"]
