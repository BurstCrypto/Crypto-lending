FROM localstack/localstack:2026.11.2@sha256:6d30142d1c8ed9af2dd91f37f6fff21fda8bbd53919483026bb955c084509d20

COPY init/10-create-queues.sh /etc/localstack/init/ready.d/10-create-queues.sh
RUN chmod 0755 /etc/localstack/init/ready.d/10-create-queues.sh
