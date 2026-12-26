FROM python:3.15-slim@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a

# Reine Standardbibliothek, keine System-Pakete noetig
# (die App misst per TCP-Connect zum DNS-Port, nicht per ICMP-Ping).
WORKDIR /app
COPY app/check.py /app/check.py

# Nicht als root laufen
RUN useradd -u 10001 -m appuser
USER 10001

EXPOSE 8080
ENV PYTHONUNBUFFERED=1 TARGETS=8.8.8.8:53,1.1.1.1:53 INTERVAL_SECONDS=30 PORT=8080 DATA_DIR=/data

ENTRYPOINT ["python", "/app/check.py"]
