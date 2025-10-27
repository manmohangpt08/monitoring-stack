FROM docker.elastic.co/elasticsearch/elasticsearch:7.16.2

ENV AWS_ACCESS_KEY_ID <AWS_ACCESS_KEY_ID>
ENV AWS_SECRET_ACCESS_KEY <AWS_SECRET_ACCESS_KEY>

RUN /usr/share/elasticsearch/bin/elasticsearch-plugin install --batch repository-s3
RUN /usr/share/elasticsearch/bin/elasticsearch-keystore create

RUN echo $AWS_ACCESS_KEY_ID | /usr/share/elasticsearch/bin/elasticsearch-keystore add --stdin s3.client.default.access_key
RUN echo $AWS_SECRET_ACCESS_KEY | /usr/share/elasticsearch/bin/elasticsearch-keystore add --stdin s3.client.default.secret_key