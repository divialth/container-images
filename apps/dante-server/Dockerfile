FROM ghcr.io/linuxserver/baseimage-alpine:3.25@sha256:76d42714c745a8f4c6592ca6f714bb82978488f57801219d264ff060b2a137c7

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
