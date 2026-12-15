FROM debian:bookworm-slim

RUN set -eux; \
  apt-get update; \
  apt-get install -y --no-install-recommends \
    gcc \
    g++ \
    libc6-dev \
    git \
    ca-certificates \
    openssl \
    curl \
    xz-utils \
    libpcre3-dev libpcre3 \
  ; \
  rm -rf /var/lib/apt/lists/*

ENV NIM_VERSION=2.4.4
ENV PATH="/opt/nim/bin:${PATH}"
ENV PATH="/root/.nimble/bin:${PATH}"

WORKDIR /tmp

RUN set -eux; \
  dpkgArch="$(dpkg --print-architecture)"; \
  case "${dpkgArch}" in \
    amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;; \
    arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;; \
    i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;; \
    armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;; \
    *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;; \
  esac; \
  curl --fail --location "$url" --output nim.tar.xz; \
  echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -; \
  mkdir -p /opt/nim; \
  tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4"; \
  rm nim.tar.xz; \
  nim --version

WORKDIR /usr/src/app

CMD ["bash"]
