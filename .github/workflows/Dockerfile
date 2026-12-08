FROM alpine:3.20

RUN apk add --no-cache openssl curl tar && adduser -D appuser

# 1) Secret trong Image Config ENV
ENV AWS_ACCESS_KEY_ID="AKIAQ7X9M2L4P8R5T1VW"
ENV AWS_SECRET_ACCESS_KEY="k9Jm2Px7Qv4Ln8Rt5Wz1Yc6Bf3Hd0GsA8Ep2KuMx"
ENV GITHUB_TOKEN="ghp_9xK4mP2vR7nQ1wL8zT5yB3cF6dJ0eH2uA4sG"

# 2) Khóa RSA truyền thống đặt ở đường dẫn chuẩn .ssh
RUN mkdir -p /home/appuser/.ssh && \
    openssl genrsa -traditional -out /home/appuser/.ssh/id_rsa 2048 && \
    chown -R appuser:appuser /home/appuser/.ssh

# 3) Mẫu ELF bị CrowdStrike gắn cờ Malicious (chỉ giải nén tĩnh, tắt quyền thực thi)
RUN mkdir -p /opt/sample && \
    curl -fsSL https://github.com/xmrig/xmrig/releases/download/v6.22.2/xmrig-6.22.2-linux-static-x64.tar.gz \
      | tar -xz --strip-components=1 -C /opt/sample xmrig-6.22.2/xmrig && \
    chmod 0644 /opt/sample/xmrig && \
    chown -R appuser:appuser /opt/sample

USER appuser
CMD ["sleep", "86400"]