# syntax=docker/dockerfile:1
# The profile resolver supplies the published base image.
ARG BASE_IMAGE=scratch
FROM ${BASE_IMAGE} AS runtime

ENV SHOPWARE_BUILD_DIR=/opt/shopware

ARG DISTRIBUTION_VERSION
ARG NODE_VERSION
ARG NODE_SHA256
ARG NPM_VERSION
ARG DEPENDENCY_REFRESH
# A checksum selects the standalone x86_64 musl archive resolved by scripts/build.py.
# Distribution profiles continue to use packages from their existing Alpine release.
RUN set -eu; \
    if [ -n "${NODE_SHA256}" ]; then \
        [ "$(apk --print-arch)" = "x86_64" ] || { echo "Standalone Node.js requires x86_64" >&2; exit 1; }; \
        apk add --no-cache libstdc++; \
        node_tmp=$(mktemp -d); \
        trap 'rm -rf "$node_tmp"' EXIT; \
        archive="node-v${NODE_VERSION}-linux-x64-musl.tar.gz"; \
        curl -fsSL "https://unofficial-builds.nodejs.org/download/release/v${NODE_VERSION}/${archive}" -o "$node_tmp/$archive"; \
        echo "${NODE_SHA256}  $node_tmp/$archive" | sha256sum -c -; \
        tar -xzf "$node_tmp/$archive" -C /usr/local --strip-components=1; \
        [ "$(node --version)" = "v${NODE_VERSION}" ]; \
        if [ -n "${NPM_VERSION}" ]; then npm install -g "npm@${NPM_VERSION}"; fi; \
    else \
        apk add --no-cache \
            --repository="https://dl-cdn.alpinelinux.org/alpine/v${DISTRIBUTION_VERSION}/main" \
            --repository="https://dl-cdn.alpinelinux.org/alpine/v${DISTRIBUTION_VERSION}/community" \
            "nodejs${NODE_VERSION:+=$NODE_VERSION}" "npm${NPM_VERSION:+=$NPM_VERSION}"; \
    fi; \
    node --version; npm --version

# Apply current scripts even when the PHP base is frozen.
COPY rootfs/ /

FROM runtime AS shopware

ARG SHOPWARE_VERSION=dev-trunk
ARG SHOPWARE_SHA
ARG DEPENDENCY_REFRESH
ARG TEMPLATE_REPOSITORY=https://github.com/shopware/shopware

RUN \
    start-mysql && \
    mysql -e "CREATE DATABASE shopware" && \
    mysqladmin --user=root password 'root' && \
    mkdir -p /opt/shopware && \
    git clone -b ${SHOPWARE_VERSION} --depth 1 "${TEMPLATE_REPOSITORY}" "${SHOPWARE_BUILD_DIR}" && \
    cd "${SHOPWARE_BUILD_DIR}" && \
        if [ -n "${SHOPWARE_SHA}" ]; then \
            git fetch --depth 1 origin "${SHOPWARE_SHA}" && \
            git checkout --detach FETCH_HEAD; \
        fi && \
        mkdir -p custom && \
        if [ -f composer.lock ] && jq -e 'any(((.packages // []) + (."packages-dev" // []))[]; .name == "maltyxx/images-generator")' composer.lock > /dev/null; then \
            rm -f composer.lock; \
        fi && \
        if [ -f composer.lock ]; then \
            composer install --no-interaction -o; \
        else \
            # Trunk's dev-tools uses a fork that already replaces maltyxx/images-generator.
            if [ "${SHOPWARE_VERSION}" != "trunk" ] && [ "${SHOPWARE_VERSION}" != "dev-trunk" ]; then \
                jq '.replace["maltyxx/images-generator"] = "*"' composer.json > composer.tmp.json && mv composer.tmp.json composer.json; \
            fi && \
            if echo "${SHOPWARE_VERSION}" | grep -qE '^v6\.6\.10\.'; then \
              jq '.conflict = (.conflict // {}) + { "squirrelphp/twig-php-syntax": "<1.11.0" }' composer.json > composer.tmp.json && mv composer.tmp.json composer.json; \
            elif echo "${SHOPWARE_VERSION}" | grep -qE '^(trunk|v6\.7\.)'; then \
              jq '.conflict["symfony/type-info"] = "<7.1.8"' composer.json > composer.tmp.json && mv composer.tmp.json composer.json; \
            fi && \
            composer update --prefer-lowest --prefer-stable --no-interaction -o; \
        fi && \
        if echo "${SHOPWARE_VERSION}" | grep -qE '^(trunk|v6\.7\.)'; then \
            APP_URL="http://localhost" php bin/console system:setup --database-url=mysql://root:root@localhost:3306/shopware -nq; \
        else \
            APP_URL="http://localhost" php bin/console system:setup --database-url=mysql://root:root@localhost:3306/shopware --generate-jwt-keys -nq; \
        fi && \
        php bin/console system:install -fnq --create-database && \
        composer clearcache && \
        rm -Rf .git && \
        rm -rf "${SHOPWARE_BUILD_DIR}/custom/plugins" && \
        mkdir -p /plugins && ln -s /plugins "${SHOPWARE_BUILD_DIR}/custom/plugins" && \
        rm -rf "${SHOPWARE_BUILD_DIR}/custom/apps" && \
        mkdir -p /apps && ln -s /apps "${SHOPWARE_BUILD_DIR}/custom/apps"

VOLUME /plugins
WORKDIR /opt/shopware
