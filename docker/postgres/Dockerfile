# syntax=docker/dockerfile:1
# PostgreSQL 18 + pgvector for the Laravel AI SDK starter.
#
# Why this image exists: the Laravel AI SDK generates embeddings
# natively, and Laravel 13's vector API (vector columns,
# Schema::ensureVectorExtensionExists(), whereVectorSimilarTo())
# works only on PostgreSQL with the pgvector extension. Railway's
# stock postgres-ssl:18 image does carry pgvector, but the exact
# Postgres and pgvector pairing inside it drifts as Railway updates
# the image, so this template builds its own database image instead: the official
# PostgreSQL 18 image plus pgvector 1.0.0 built from the official
# v1.0.0 tag (released 2026-12-08). PGDG, the PostgreSQL project's
# own apt repository, had no 1.0.0 package on 2026-12-08 (newest
# was 0.8.7), so the extension is compiled from the tagged source
# and pinned by the build gate below; switch back to the PGDG apt
# pin when PGDG publishes 1.0.0. Versions are pinned exactly; a
# patch release is a deliberate bump of those pins, never a silent
# drift.
#
# Existing deployments are protected by construction:
# - Same major version (18) as the stock image it replaces, so
#   existing data directories stay readable. A major version
#   change would not be done this way; it needs dump + restore.
# - PGDATA is /var/lib/postgresql/data/pgdata: the cluster lives
#   in the pgdata subdirectory of the volume mount, the layout the
#   stock Railway image uses, so existing volumes keep working.
#   initdb refuses to run directly in a fresh volume's mount point
#   (it contains a lost+found directory). (The official image's own
#   default moved to a versioned subdirectory in 18; without this
#   pin its entrypoint refuses the existing layout.)
# - The service keeps the stock variable contract
#   (POSTGRES_USER / POSTGRES_PASSWORD / POSTGRES_DB /
#   DATABASE_URL), so the app service needs no change.

FROM postgres:18.7@sha256:eb63372c1e05c755f55fa30cbd07aecc443676fc6c0fa90b9002d01537841e1a

# pgvector 1.0.0 from the official v1.0.0 tag, compiled against
# PostgreSQL 18. Build tools are purged in the same layer so the
# runtime image carries no compiler. openssl generates the
# self-signed TLS certificate at first init (see
# initdb.d/20-ssl-certs.sh).
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        git \
        openssl \
        postgresql-server-dev-18 \
    && git clone --branch v1.0.0 --depth 1 https://github.com/pgvector/pgvector.git /tmp/pgvector \
    && make -C /tmp/pgvector \
    && make -C /tmp/pgvector install \
    && rm -rf /tmp/pgvector \
    && apt-get purge -y --auto-remove \
        build-essential \
        git \
        postgresql-server-dev-18 \
    && rm -rf /var/lib/apt/lists/*

# Fail the BUILD, not the deploy, if the stack is not exactly
# what this template promises.
RUN postgres --version | grep -q 'PostgreSQL) 18.7' \
    && grep -q "default_version = '1.0.0'" /usr/share/postgresql/18/extension/vector.control \
    && openssl version > /dev/null

# Pin the data directory to the layout existing deployments
# already use (see header). The template's volume mounts at
# /var/lib/postgresql/data; the cluster lives in its pgdata
# subdirectory.
ENV PGDATA=/var/lib/postgresql/data/pgdata

# The official entrypoint runs everything in
# /docker-entrypoint-initdb.d once, at first start on an empty
# data directory. 10-pgvector.sql creates the vector extension
# in the application database (POSTGRES_DB); 20-ssl-certs.sh
# generates a self-signed TLS certificate into the data
# directory and switches ssl on, matching the behaviour of the
# stock Railway SSL image this replaces. Neither runs again on
# an existing data directory, so an upgraded deployment keeps
# its data and settings untouched.
COPY initdb.d/10-pgvector.sql /docker-entrypoint-initdb.d/10-pgvector.sql
COPY initdb.d/20-ssl-certs.sh /docker-entrypoint-initdb.d/20-ssl-certs.sh
RUN chmod +x /docker-entrypoint-initdb.d/20-ssl-certs.sh
