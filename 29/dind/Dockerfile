#
# NOTE: THIS DOCKERFILE IS GENERATED VIA "apply-templates.sh"
#
# PLEASE DO NOT EDIT IT DIRECTLY.
#

FROM docker:29-cli

# Runtime dependencies:
# - https://github.com/moby/moby/blob/864598f8c2677189e308eb4a3b3c0dd41fc06599/project/PACKAGERS.md#runtime-dependencies#runtime-dependencies
# - https://github.com/docker/packaging/blob/0ba325d178593583f190dc91566214a85c3880ad/pkg/docker-engine/deb/control#L24-L36
RUN set -eux; \
	apk add --no-cache \
		ip6tables \
		iptables \
		openssl \
		pigz \
		shadow-uidmap \
		xz \
	;

# dind might be used on systems where the nf_tables kernel module isn't available. In that case,
# we need to switch over to xtables-legacy. See https://github.com/docker-library/docker/issues/463
RUN set -eux; \
	apk add --no-cache iptables-legacy; \
# set up a symlink farm we can use PATH to switch to legacy with
	mkdir -p /usr/local/sbin/.iptables-legacy; \
# https://gitlab.alpinelinux.org/alpine/aports/-/blob/a7e1610a67a46fc52668528efe01cee621c2ba6c/main/iptables/APKBUILD#L77
	for f in \
		iptables \
		iptables-save \
		iptables-restore \
		ip6tables \
		ip6tables-save \
		ip6tables-restore \
	; do \
# "iptables-save" -> "iptables-legacy-save", "ip6tables" -> "ip6tables-legacy", etc.
# https://pkgs.alpinelinux.org/contents?branch=v3.25&name=iptables-legacy&arch=x86_64
		b="$(command -v "${f/tables/tables-legacy}")"; \
		"$b" --version; \
		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; \
	done; \
# verify it works (and gets us legacy)
	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; \
	iptables --version | grep legacy

# set up subuid/subgid so that "--userns-remap=default" works out-of-the-box
RUN set -eux; \
	addgroup -S dockremap; \
	adduser -S -G dockremap dockremap; \
	echo 'dockremap:165536:65536' >> /etc/subuid; \
	echo 'dockremap:165536:65536' >> /etc/subgid

RUN set -eux; \
	\
	apkArch="$(apk --print-arch)"; \
	case "$apkArch" in \
		'x86_64') \
			url='https://download.docker.com/linux/static/stable/x86_64/docker-engine_29.10.2.tgz'; \
			sha256='8d6edf6bfcb05b6506962955820b079b938810af04413a2b971230e18bac158d'; \
			;; \
		'armhf') \
			url='https://download.docker.com/linux/static/stable/armel/docker-engine_29.10.2.tgz'; \
			sha256='e56941ba87ce28bf12904ed08ed0d0b0981e01618427014bbcf422801a6db806'; \
			;; \
		'armv7') \
			url='https://download.docker.com/linux/static/stable/armhf/docker-engine_29.10.2.tgz'; \
			sha256='e44c24626e370e4c7fb419f2e0be5aefe38dfc7df35e71758eab0c4cabd5288f'; \
			;; \
		'aarch64') \
			url='https://download.docker.com/linux/static/stable/aarch64/docker-engine_29.10.2.tgz'; \
			sha256='6cd14ae41c83362fa7e14bd2370ecb388c0b9a18563fd5648d0934005811b1db'; \
			;; \
		'ppc64le') \
			url='https://download.docker.com/linux/static/stable/ppc64le/docker-engine_29.10.2.tgz'; \
			sha256='19e80efe618885243662cc0db47e74b5fc1bdb8de8303bcb6df50d37bfcc93bf'; \
			;; \
		'riscv64') \
			url='https://download.docker.com/linux/static/stable/riscv64/docker-engine_29.10.2.tgz'; \
			sha256='bf731e3a86854b146a1ff36a7bf745aa1a33270143be30fc5456a46e2c758b48'; \
			;; \
		's390x') \
			url='https://download.docker.com/linux/static/stable/s390x/docker-engine_29.10.2.tgz'; \
			sha256='3224ea9c54968d5716fc228d070da85320f612dee3ea588699ceda32785b69e8'; \
			;; \
		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; \
	esac; \
	\
	wget -O 'docker.tgz' "$url"; \
	echo "$sha256 *"'docker.tgz' | sha256sum -c -; \
	\
	tar --extract \
		--file docker.tgz \
		--strip-components 1 \
		--directory /usr/local/bin/ \
		--no-same-owner \
# only "bin" (not the "doc" directory with a README and LICENSE we do not want in /usr/local/bin)
		'bin' \
	; \
	rm docker.tgz; \
	\
	dockerd --version

# the "embedded containerd" means we only need the shim and "ctr" from containerd (not the whole daemon): https://github.com/moby/moby/pull/53388 (makes for a smaller image)
RUN set -eux; \
	\
	apkArch="$(apk --print-arch)"; \
	case "$apkArch" in \
		'x86_64') \
			url='https://github.com/containerd/containerd/releases/download/v2.4.3/containerd-static-2.4.3-linux-amd64.tar.gz'; \
			sha256='3c04696609939393e9943924009ce39177bdf0718d742b35796cb2b42adcbf05'; \
			;; \
		'aarch64') \
			url='https://github.com/containerd/containerd/releases/download/v2.4.3/containerd-static-2.4.3-linux-arm64.tar.gz'; \
			sha256='37ce3afd1cfc9de12b6fa9998867af9c4948003cb12e757fdbabddb9f607680f'; \
			;; \
		'ppc64le') \
			url='https://github.com/containerd/containerd/releases/download/v2.4.3/containerd-static-2.4.3-linux-ppc64le.tar.gz'; \
			sha256='efe73508012019cf66be018a026149b258f22c93b47371ac23ce21648f695a6e'; \
			;; \
		'riscv64') \
			url='https://github.com/containerd/containerd/releases/download/v2.4.3/containerd-static-2.4.3-linux-riscv64.tar.gz'; \
			sha256='cc36b342c06e31f302145eb7b06c8e7494021cffc152f4fab4804940b5e14455'; \
			;; \
		's390x') \
			url='https://github.com/containerd/containerd/releases/download/v2.4.3/containerd-static-2.4.3-linux-s390x.tar.gz'; \
			sha256='182c9848d3f322fb282301cc8d45740fa499548df5c4b20e354d80b20b5328d0'; \
			;; \
		*) echo >&2 "error: unsupported 'containerd.tgz' architecture ($apkArch)"; exit 1 ;; \
	esac; \
	\
	wget -O 'containerd.tgz' "$url"; \
	echo "$sha256 *"'containerd.tgz' | sha256sum -c -; \
	\
	tar --extract \
		--file containerd.tgz \
		--strip-components 1 \
		--directory /usr/local/bin/ \
		--no-same-owner \
		'bin/containerd-shim-runc-v2' \
		'bin/ctr' \
	; \
	rm containerd.tgz; \
	\
	ctr --version

RUN set -eux; \
	\
	apkArch="$(apk --print-arch)"; \
	case "$apkArch" in \
		'x86_64') \
			url='https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.amd64'; \
			sha256='50dcc0b257d724fe07f3852c2dda52340223f038227c7572644eec870741223e'; \
			;; \
		'armhf') \
			url='https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.armel'; \
			sha256='339e33a5ee914e902b938e8fdc3487110f240dd82f23fadefa53c169c2982d06'; \
			;; \
		'armv7') \
			url='https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.armhf'; \
			sha256='411d8039888d71a167e6125f5bef2aef71f2ab80769c507cbeb7f51ba54f6392'; \
			;; \
		'aarch64') \
			url='https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.arm64'; \
			sha256='07b52aee923cc432c38fe4fb6809a08fc6471994efed650af3635350588a20be'; \
			;; \
		'ppc64le') \
			url='https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.ppc64le'; \
			sha256='e773f7c88e536edfbd690ce3aa4efb192beaeabeeaedf8dd4400aff91a97c028'; \
			;; \
		'riscv64') \
			url='https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.riscv64'; \
			sha256='780dd7e9e269d94c759c8578ef030b18c8d22fc4a43b8209465d5e485015f9bb'; \
			;; \
		's390x') \
			url='https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.s390x'; \
			sha256='159738a9e973b5c74aa9dec39845c36809d9dbf61fd2bc859f6a455436c17976'; \
			;; \
		*) echo >&2 "error: unsupported 'runc' architecture ($apkArch)"; exit 1 ;; \
	esac; \
	\
	wget -O 'runc' "$url"; \
	echo "$sha256 *"'runc' | sha256sum -c -; \
	\
	chmod +x runc; \
	mv -vT runc /usr/local/bin/runc; \
	runc --version

# https://github.com/moby/moby/tree/master/hack/dind
ENV DIND_COMMIT 8d9e3502aba39127e4d12196dae16d306f76993d

RUN set -eux; \
	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; \
	chmod +x /usr/local/bin/dind

COPY dockerd-entrypoint.sh /usr/local/bin/

VOLUME /var/lib/docker
EXPOSE 2375 2376

ENTRYPOINT ["dockerd-entrypoint.sh"]
CMD []
