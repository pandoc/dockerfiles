#   ____
#  / ___|___  _ __ ___
# | |   / _ \| '__/ _ \
# | |__| (_) | | |  __/
#  \____\___/|_|  \___|
#
FROM pandoc/minimal:edge-alpine

# Additional packages frequently used during conversions
# hadolint ignore=DL3018
RUN apk --no-cache add rsvg-convert

# Install pandoc-crossref
RUN <<EOF
set -eux
apk --no-cache add curl
url_base='https://github.com/lierdakil/pandoc-crossref/releases/download';
case "$(uname -m)" in
    ('x86_64')
        arch="X64"
        crossref_hash=a986024a9828d6766f0d57509ee49bcf151265dfbadeb0f92143fc987ef7cc66
        ;;
    ('aarch64')
        arch="ARM64"
        crossref_hash=a7861524346b2a554d2ba267ff404407e387480394533efe6310c6de066b5ef0
        ;;
    (*)
        echo >&2 "error: unsupported architecture '$(uname -m)'"
        exit 1
        ;;
esac
version="v0.3.27"
filename="pandoc-crossref-Linux-${arch}.tar.xz"
curl --proto '=https' --tlsv1.3 -sSfL -o /tmp/pandoc-crossref.tar.xz \
    "${url_base}/${version}/pandoc-crossref-linux-${arch}.tar.xz"
echo "$crossref_hash /tmp/pandoc-crossref.tar.xz" | sha256sum -c
tar -xf /tmp/pandoc-crossref.tar.xz -C /usr/local/bin pandoc-crossref
# Remove archive
rm /tmp/pandoc-crossref.tar.xz
# Curl is no longer needed
apk del curl
EOF

# Install verstat
RUN <<EOF
set -eux
apk --no-cache add curl
curl --proto '=https' --tlsv1.3 -sSfL -o /tmp/verstat.tar.xz \
    "https://codeberg.org/pandoc/verstat/archive/main.tar.gz"
tar -xf /tmp/verstat.tar.xz -C /tmp
mv /tmp/verstat/verstat.lua /usr/local/bin/verstat
verstat update
# Remove dir and archive
rm -rf /tmp/verstat.tar.xz /tmp/verstat
# Curl is no longer needed
apk del curl
EOF
