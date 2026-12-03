FROM nginx:stable-alpine-slim@sha256:e9eaa7298465eab06d618c51556fdcf3fb5061f9ff40bd28ee898fbd7ee7f900

RUN apk upgrade --no-cache busybox busybox-binsh ssl_client libcrypto3 libssl3

ARG GIT_COMMIT_SHA="unknown"

RUN printf '%s' "${GIT_COMMIT_SHA}" > /usr/share/nginx/html/commit-sha.txt

COPY index.html /usr/share/nginx/html/index.html

RUN rm -f /usr/share/nginx/html/50x.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
