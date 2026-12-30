FROM diegosouzapw/omniroute:next-web

USER root

RUN apt update && apt install -y \
    xvfb \
    x11vnc \
    && rm -rf /var/lib/apt/lists/*

COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]

CMD ["node", "dev/run-standalone.mjs"]
