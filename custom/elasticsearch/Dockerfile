ARG ES_VERSION=9.5.7
FROM docker.elastic.co/elasticsearch/elasticsearch:${ES_VERSION}

# No default: takes the version above.
ARG ES_VERSION
ARG VELOCITY_VERSION=2.0.1

RUN bin/elasticsearch-plugin install --batch analysis-smartcn \
 && bin/elasticsearch-plugin install --batch \
    "https://github.com/Ahoo-Wang/elasticsearch-script-velocity/releases/download/v${ES_VERSION}-${VELOCITY_VERSION}/elasticsearch-script-velocity-${ES_VERSION}-${VELOCITY_VERSION}.zip" \
 && bin/elasticsearch-plugin install --batch \
    "https://release.infinilabs.com/analysis-ik/stable/elasticsearch-analysis-ik-${ES_VERSION}.zip"
