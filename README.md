# Secure delivery pipeline

A minimal static web container used to demonstrate security gates before artifact publication. CI scans the source tree, builds a non-root container, produces a CycloneDX SBOM and blocks high or critical findings with available fixes. Unfixed findings are outside this particular blocking policy and must still be reviewed.

Run locally with Docker:

    docker build -t secure-web .
    docker run --rm -p 127.0.0.1:8080:8080 secure-web

The pipeline uploads the SBOM as an artifact. A version tag publishes the image to GHCR only after the security job passes. No production deployment or compliance certification is implied. Vulnerability feeds change over time; a previously green run can fail later.
