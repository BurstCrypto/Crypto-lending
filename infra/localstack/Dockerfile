FROM localstack/localstack:2026.12.2@sha256:349da56192e867d06d2abb12738922be402bbd2d547f96e352ea6520bd1a51e3

COPY init/10-create-queues.sh /etc/localstack/init/ready.d/10-create-queues.sh
RUN chmod 0755 /etc/localstack/init/ready.d/10-create-queues.sh
