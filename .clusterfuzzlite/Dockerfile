# Build image for the ClusterFuzzLite fuzzers (see .github/workflows/clusterfuzzlite.yml).
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:30ece0bc85d3fb059d89931e509c5e3b367434de2fa69a23d83eed61e44fe6f6
COPY romarr/ $SRC/romarr/romarr/
COPY fuzz/ $SRC/romarr/fuzz/
WORKDIR $SRC/romarr
COPY .clusterfuzzlite/build.sh $SRC/
