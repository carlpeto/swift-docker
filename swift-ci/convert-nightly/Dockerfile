ARG source_build_image

FROM ${source_build_image}

RUN groupadd -g 998 build-user && \
    useradd -m -r -u 998 -g build-user build-user

ENV DEBIAN_FRONTEND="noninteractive"

RUN apt-get -y update && apt-get -y install \
  build-essential       \
  vim \
  sed \
  gawk \
  man \
  file \
  manpages-posix \
  cmake                 \
  icu-devtools          \
  libc++-18-dev         \
  libc++abi-18-dev      \
  libicu-dev            \
  libedit-dev           \
  libsqlite3-dev        \
  python3-six           \
  python3-pip           \
  python3-pkg-resources \
  python3-psutil        \
  python3-setuptools    \
  ninja-build           \
  rsync                 \
  swig                  \
  systemtap-sdt-dev     \
  uuid-dev              \
  zip

COPY swift-ci/dependencies/requirements.txt /dependencies/
RUN pip3 install -r /dependencies/requirements.txt --break-system-packages

USER build-user

WORKDIR /home/build-user

