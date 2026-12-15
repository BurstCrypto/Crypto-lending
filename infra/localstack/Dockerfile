FROM localstack/localstack:2026.11.3@sha256:e6b9e018ef4198d00bb9e49cdf53a9caa407fd9d0a584bb7bc54fb73a8d21698

COPY init/10-create-queues.sh /etc/localstack/init/ready.d/10-create-queues.sh
RUN chmod 0755 /etc/localstack/init/ready.d/10-create-queues.sh
