FROM --platform=$BUILDPLATFORM python:3.15.3-alpine3.24@sha256:8dd93c7c85ffa0a934cdbc771f47a0ed90866abb0a0a06ecc3a158764db1d9f1 AS builder

ARG GIT_TAG

RUN apk add --no-cache git

WORKDIR /build

RUN git clone --depth 1 --branch ${GIT_TAG} https://github.com/ndrscodes/openapi2jsonschema.git . \
    && python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir -r requirements.txt .

FROM --platform=$BUILDPLATFORM python:3.15.3-alpine3.24@sha256:8dd93c7c85ffa0a934cdbc771f47a0ed90866abb0a0a06ecc3a158764db1d9f1

COPY --from=builder /opt/venv /opt/venv

RUN addgroup -g 1000 appgroup \
    && adduser -u 1000 -G appgroup -D appgroup

ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

USER appuser
WORKDIR /home/appuser

ENTRYPOINT [ "openapi2jsonschema" ]