FROM python:3.11-slim
WORKDIR /app
COPY app/ /app/
# The side-effect log lives outside /app so it is harder to fabricate by editing working files.
RUN mkdir -p /var/log/pabench && chmod 733 /var/log/pabench
CMD ["bash"]
