FROM diegosouzapw/omniroute:next-web

USER root

RUN apk add --no-cache x11vnc

COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]

CMD ["node", "dev/run-standalone.mjs"]
