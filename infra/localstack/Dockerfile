FROM localstack/localstack:2026.12.0@sha256:f059040ff2411b452c1970e7f2ec4cb6e790e3db1b983031f8776018d770042e

COPY init/10-create-queues.sh /etc/localstack/init/ready.d/10-create-queues.sh
RUN chmod 0755 /etc/localstack/init/ready.d/10-create-queues.sh
