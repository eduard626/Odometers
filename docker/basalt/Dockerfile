# syntax=docker/dockerfile:1
# This file follows the upstream build route:
#   third_party/basalt/.docker/Dockerfile and third_party/basalt/.gitlab-ci.yml
# The build context is the repo root.

# The digest sets the image. The tag is for the reader.
ARG UBUNTU_IMAGE=ubuntu:jammy-20261214.1@sha256:f8094bc50f643efc04935a4bc01e4050c7e117cfaefc6653c8215aa876f7762f

FROM ${UBUNTU_IMAGE} AS builder

ARG DEBIAN_FRONTEND=noninteractive
ARG LLVM_VERSION=21
# This was the latest CMake release on the date of Basalt 0.1.7.
ARG CMAKE_VERSION=4.2.3

ENV CC=clang-${LLVM_VERSION}
ENV CXX=clang++-${LLVM_VERSION}

RUN set -eux \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
      autoconf \
      autoconf-archive \
      automake \
      bison \
      build-essential \
      ca-certificates \
      curl \
      git \
      libftdi-dev \
      libgl1-mesa-dev \
      libglu1-mesa-dev \
      libltdl-dev \
      libtool \
      libudev-dev \
      libusb-1.0-0-dev \
      libx11-dev \
      libxcursor-dev \
      libxi-dev \
      libxinerama-dev \
      libxrandr-dev \
      libxtst-dev \
      ninja-build \
      pkg-config \
      python3-pip \
      python3-venv \
      tar \
      unzip \
      zip \
    && curl -fsSL https://apt.llvm.org/llvm-snapshot.gpg.key -o /etc/apt/trusted.gpg.d/apt.llvm.org.asc \
    && echo "deb http://apt.llvm.org/jammy/ llvm-toolchain-jammy-${LLVM_VERSION} main" > /etc/apt/sources.list.d/llvm.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
      "clang-${LLVM_VERSION}" \
      "lld-${LLVM_VERSION}" \
      "llvm-${LLVM_VERSION}" \
    && python3 -m pip install --no-cache-dir "cmake==${CMAKE_VERSION}" \
    && rm -rf /var/lib/apt/lists/*

# Dockerfile.dockerignore limits this copy to the Basalt source and the vcpkg git history.
# Do not name these paths in COPY. If a path is missing, COPY fails before the check below.
COPY . /src
WORKDIR /src/third_party/basalt
# vcpkg reads port versions from its git history.
RUN test -f vcpkg.json \
    && test -f thirdparty/vcpkg/bootstrap-vcpkg.sh \
    && test -f /src/.git/modules/third_party/basalt/modules/thirdparty/vcpkg/HEAD \
    || { echo "ERROR: Submodule not found. Run: git submodule update --init --recursive third_party/basalt" >&2; exit 1; }

RUN ./thirdparty/vcpkg/bootstrap-vcpkg.sh -disableMetrics

# Upstream uses x86-64-v3 for its amd64 release binaries.
ARG CXX_MARCH=x86-64-v3
# Decrease JOBS if the build uses too much memory.
ARG JOBS=8
ENV VCPKG_MAX_CONCURRENCY=${JOBS}

# This step builds all vcpkg dependencies. The cache mount keeps them for the next build.
# Set the install prefix here. Basalt ignores the prefix option of cmake --install.
RUN --mount=type=cache,id=basalt-vcpkg-archives,target=/root/.cache/vcpkg/archives \
    cmake --preset release \
      -DCMAKE_INSTALL_PREFIX=/opt/basalt \
      -DCXX_MARCH="${CXX_MARCH}" \
      -DVCPKG_TARGET_TRIPLET=x64-linux \
      -DBASALT_BUILD_SHARED_LIB=ON

RUN cmake --build --preset release -j "${JOBS}" \
    && ctest --preset release --no-tests=error \
    && cmake --install build/release --strip


FROM ${UBUNTU_IMAGE}

# This package list comes from third_party/basalt/scripts/install.sh.
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      libegl1 \
      libgl1 \
      libglu1-mesa \
      libx11-6 \
      libxcursor1 \
      libxi6 \
      libxinerama1 \
      libxrandr2 \
      libxtst6 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/basalt /usr/local
RUN ldconfig && basalt_vio --help > /dev/null
