# Build image for the ClusterFuzzLite fuzzers (see .github/workflows/clusterfuzzlite.yml).
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:a7d264f69c3de7d5d82503d99e3007502c01fac2151c8e2b207d52375dd30136
COPY . $SRC/romarr
WORKDIR $SRC/romarr
COPY .clusterfuzzlite/build.sh $SRC/
