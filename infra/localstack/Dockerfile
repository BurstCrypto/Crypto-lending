FROM localstack/localstack:2026.11.1@sha256:731df9eb676c93f8f03e3dc14bb0f1b96ba6e77e0b0f5c46f730189686a80f56

COPY init/10-create-queues.sh /etc/localstack/init/ready.d/10-create-queues.sh
RUN chmod 0755 /etc/localstack/init/ready.d/10-create-queues.sh
