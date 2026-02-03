# Choosing base image, downloaded from remote repository (Docker hub): Alpine 3.20.3
# The latest version of the 3.20-line is 3.20.8 and should probably be used for security
# updates. Just using `FROM alpine:3.20` would always use the latest 3.20-version
# available. Choosing a pinned base image ensures reproducible builds.
FROM alpine:3.20.3
# Install system-level runtime dependencies. Don't store apk index to keep docker
# image minimal: `--no-cache`.
# - python3 / py3-pip: Python runtime and package installer
# - libpq: PostgreSQL client library required by psycopg
# - figlet: dependency used by the application for formatting headings
RUN apk add --no-cache python3 py3-pip libpq figlet
# Set the working directory inside the container. All subsequent
# COPY, RUN and CMD instructions operate relative to this directory.
WORKDIR /app
# Copy only files required at runtime and for dependency resolution:
# application source, metadata, and templates
COPY mixologyfy.py pyproject.toml index.html.jinja ./
# Create virtual environment inside the container and install the application and its
# dependencies into it.
RUN python -m venv /opt/venv && \
    /opt/venv/bin/pip install --no-cache-dir .
# App specific configuration via environtmen variable
ENV APP_TEMPLATE_PATH="/app/index.html.jinja"
ENV PATH=/opt/venv/bin:$PATH
# Drop root privileges, run application as unpriviledged user (principle of least
# privilege).
USER 10000
CMD ["/opt/venv/bin/python3", "mixologyfy.py"]
