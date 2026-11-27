FROM python:3.15-slim@sha256:63bb298d2b7b88f176f51b5189f54ce6535c997682ea70885d2132f5d473a8a5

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
