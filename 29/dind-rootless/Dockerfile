#
# NOTE: THIS DOCKERFILE IS GENERATED VIA "apply-templates.sh"
#
# PLEASE DO NOT EDIT IT DIRECTLY.
#

FROM docker:29-dind

# busybox "ip" is insufficient:
#   [rootlesskit:child ] error: executing [[ip tuntap add name tap0 mode tap] [ip link set tap0 address 02:50:00:00:00:01]]: exit status 1
# slirp4netns is recommended as rootlesskit's net driver
# https://github.com/rootless-containers/rootlesskit/blob/be156df0429551f5c23dc61dd07201b33076ff1d/docs/network.md#--netslirp4netns-recommended
RUN apk add --no-cache iproute2 fuse-overlayfs slirp4netns

# "/run/user/UID" will be used by default as the value of XDG_RUNTIME_DIR
RUN mkdir /run/user && chmod 1777 /run/user

# create a default user preconfigured for running rootless dockerd
RUN set -eux; \
	adduser -h /home/rootless -g 'Rootless' -D -u 1000 rootless; \
	echo 'rootless:100000:65536' >> /etc/subuid; \
	echo 'rootless:100000:65536' >> /etc/subgid

RUN set -eux; \
	\
	apkArch="$(apk --print-arch)"; \
	case "$apkArch" in \
		'x86_64') \
			url='https://download.docker.com/linux/static/stable/x86_64/docker-rootless-extras-29.10.2.tgz'; \
			sha256='6d5c1ca19b94d47a7fe07af0156fb1a228728880d2a45baaa013afa39bf2d200'; \
			;; \
		'armhf') \
			url='https://download.docker.com/linux/static/stable/armel/docker-rootless-extras-29.10.2.tgz'; \
			sha256='5bd076dd4e26b45b03c613310822203aa4db332220693357379359a5074fcd38'; \
			;; \
		'armv7') \
			url='https://download.docker.com/linux/static/stable/armhf/docker-rootless-extras-29.10.2.tgz'; \
			sha256='52d8e0804aa8473d8d227e09a902ba670fad9de48089decbd446b9eedad54862'; \
			;; \
		'aarch64') \
			url='https://download.docker.com/linux/static/stable/aarch64/docker-rootless-extras-29.10.2.tgz'; \
			sha256='9cdadfde2a77c27308ed06d0b610e9ddaf8b21449cb38f99f674020de91fc932'; \
			;; \
		'ppc64le') \
			url='https://download.docker.com/linux/static/stable/ppc64le/docker-rootless-extras-29.10.2.tgz'; \
			sha256='c33e26a86d819a49b81e59acd79d7a5814162d5d7450a6c414d95403e9ab6155'; \
			;; \
		'riscv64') \
			url='https://download.docker.com/linux/static/stable/riscv64/docker-rootless-extras-29.10.2.tgz'; \
			sha256='32857b970864864dc83471aa66ece274e44d9581e5359b997a30ffb98af23914'; \
			;; \
		's390x') \
			url='https://download.docker.com/linux/static/stable/s390x/docker-rootless-extras-29.10.2.tgz'; \
			sha256='0074bfbc9eaa452f0ec48b2758b11b095890a4d1ba22e5e2bb65e25a5b0b63c2'; \
			;; \
		*) echo >&2 "error: unsupported 'rootless.tgz' architecture ($apkArch)"; exit 1 ;; \
	esac; \
	\
	wget -O 'rootless.tgz' "$url"; \
	echo "$sha256 *"'rootless.tgz' | sha256sum -c -; \
	\
	tar --extract \
		--file rootless.tgz \
		--strip-components 1 \
		--directory /usr/local/bin/ \
		'docker-rootless-extras/rootlesskit' \
	; \
	rm rootless.tgz; \
	\
	rootlesskit --version

# pre-create "/var/lib/docker" for our rootless user
RUN set -eux; \
	mkdir -p /home/rootless/.local/share/docker; \
	chown -R rootless:rootless /home/rootless/.local/share/docker
VOLUME /home/rootless/.local/share/docker
USER rootless
