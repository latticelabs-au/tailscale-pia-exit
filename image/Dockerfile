# Fused single-container image: PIA WireGuard tunnel + Tailscale exit node.
#
# Base: thrnz/docker-wireguard-pia (does PIA's native WireGuard token/addKey
# registration and runs the kill switch). Tailscale's static binaries are
# grafted on and started via the base image's POST_UP hook, so tailscaled
# comes up only after the tunnel is up, and is re-asserted after every
# reconnect.
#
# Because everything runs in one container, the firewall holes for Tailscale
# are punched with the SAME iptables binary the kill switch uses - the whole
# class of legacy-vs-nftables backend mismatch bugs is gone by construction.

# Tailscale by version tag. Docker Hub's floating `stable` tag stopped
# following Tailscale's stable releases at 1.104.7 (12 Nov 2026) while 1.106.x
# became stable, so weekly rebuilds kept shipping binaries with known CVEs.
# The publish workflow passes TS_VERSION: the container version Tailscale's
# stable channel names (ContainersVersion at
# https://pkgs.tailscale.com/stable/?mode=json), so every rebuild follows
# stable patches and new stable lines. The default is only for local builds.
ARG TS_VERSION=1.106
FROM tailscale/tailscale:v${TS_VERSION} AS tailscale

FROM thrnz/docker-wireguard-pia:latest

# The base image is rebuilt upstream on its own schedule and can lag behind
# Alpine security fixes, so upgrade its packages here (same Alpine branch, no
# new packages). wireguard-tools is held back: the base image patches
# /usr/bin/wg-quick after installing it (so it works without --privileged),
# and upgrading the package would silently replace the patched script. The
# grep fails the build instead of publishing an image without that patch.
RUN apk upgrade --no-cache --ignore wireguard-tools wireguard-tools-wg wireguard-tools-wg-quick && \
    grep -q ALLOW_MISSING_IPTABLES_RULES /usr/bin/wg-quick

COPY --from=tailscale /usr/local/bin/tailscaled /usr/local/bin/tailscaled
COPY --from=tailscale /usr/local/bin/tailscale /usr/local/bin/tailscale

COPY tailscale-up.sh /opt/tailscale-up.sh
RUN chmod +x /opt/tailscale-up.sh

# POST_UP starts tailscaled once the tunnel is up; POST_RECONNECT re-punches
# the firewall holes and re-ups after the base image rebuilds its rules.
ENV POST_UP=/opt/tailscale-up.sh \
    POST_RECONNECT=/opt/tailscale-up.sh \
    TS_DEBUG_FIREWALL_MODE=nftables

VOLUME /var/lib/tailscale
