FROM debian:10

RUN sed -i 's/deb.debian.org/archive.debian.org/g' /etc/apt/sources.list && \
    sed -i 's/security.debian.org/archive.debian.org\/debian-security/g' /etc/apt/sources.list && \
    sed -i '/buster-updates/d' /etc/apt/sources.list

RUN apt-get update && apt-get full-upgrade -y \
    && apt-get install -y curl gnupg git usbutils udev \
    && echo "deb https://packages.cloud.google.com/apt coral-edgetpu-stable main" | tee /etc/apt/sources.list.d/coral-edgetpu.list \
    && curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add - \
    && apt-get update \
    && apt-get install -y libedgetpu1-std python3-pycoral \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir $HOME/coral && cd $HOME/coral \
    && git clone https://github.com/google-coral/pycoral.git
