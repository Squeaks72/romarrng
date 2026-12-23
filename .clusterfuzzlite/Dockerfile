# Build image for the ClusterFuzzLite fuzzers (see .github/workflows/clusterfuzzlite.yml).
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:01a73cbae6f5d707f3c9133234ae8000d627f8d9463083cd9dbd5685b61e1376
COPY romarr/ $SRC/romarr/romarr/
COPY fuzz/ $SRC/romarr/fuzz/
WORKDIR $SRC/romarr
COPY .clusterfuzzlite/build.sh $SRC/
