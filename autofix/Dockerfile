FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

COPY install_tools.sh /build/install_tools.sh
RUN /build/install_tools.sh

USER autofix
WORKDIR /home/autofix

