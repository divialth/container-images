FROM ghcr.io/linuxserver/baseimage-alpine:3.25@sha256:3f24289803ab07ed1a6326031e1580dd8ee3770b0f4731d3b75e3549805202fa

# set version label
ARG BUILD_DATE
ARG VERSION
LABEL build_version="Version:- ${VERSION} Build-date:- ${BUILD_DATE}"
LABEL maintainer="divialth"

# renovate: datasource=repology depName=alpine_3_25/dante-server versioning=loose
ENV DANTE_VERSION="1.4.4-r1"

RUN \
    echo "**** install packages ****" && \
    apk add --no-cache \
    dante-server="${DANTE_VERSION}" && \
    echo "**** cleanup ****" && \
    rm -rf \
    /tmp/*

# copy local files
COPY ./apps/dante-server/root /

# ports and volumes
EXPOSE 1080

VOLUME /config
