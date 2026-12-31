# Build image for the ClusterFuzzLite fuzzers (see .github/workflows/clusterfuzzlite.yml).
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:3644bf12da09a918fcbb3aacfc55e137300169cac657a1e33be3008fa4787ccc
# The OSS-Fuzz compiler bootstrap needs root for kernel setup and ownership.
# Its supported BUILD_UID setting drops privileges before running build.sh.
ENV BUILD_UID=10001
COPY romarr/ $SRC/romarr/romarr/
COPY fuzz/ $SRC/romarr/fuzz/
WORKDIR $SRC/romarr
COPY .clusterfuzzlite/build.sh $SRC/
