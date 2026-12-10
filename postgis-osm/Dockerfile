FROM postgis/postgis:16-3.6

RUN apt-get update \
    && apt-get -y install --no-install-recommends --allow-change-held-packages \
    postgresql-16 \
    unzip \
    curl \
    wget \
    postgis \
    osm2pgsql

WORKDIR /work
