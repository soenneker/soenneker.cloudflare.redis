FROM redis:latest
RUN install -d -m 0700 -o redis -g redis /opt/redis-runtime
COPY start-redis.sh /usr/local/bin/start-redis.sh
USER redis
WORKDIR /opt/redis-runtime
EXPOSE 6379
ENTRYPOINT ["/bin/sh", "/usr/local/bin/start-redis.sh"]
