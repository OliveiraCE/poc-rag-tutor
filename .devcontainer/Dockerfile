# syntax=docker/dockerfile:1.6

FROM mcr.microsoft.com/devcontainers/python:1-3.12-bookworm

WORKDIR /workspaces/poc-rag-eadconect

RUN rm -f /etc/apt/sources.list.d/yarn.list \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
    build-essential \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

COPY poc-rag-eadconect/requirements.txt /tmp/requirements.txt

RUN --mount=type=cache,target=/root/.cache/pip \
    python -m pip install --upgrade pip \
    && pip install -r /tmp/requirements.txt
