# Job image for the in-cluster GitLab runner (pushed to registry.mahoney.ltd/opsarray/gitlab-runner)
FROM docker:29.10.1
RUN apk add --no-cache curl jq openssl git rsync bash aws-cli
RUN curl -fsSLo /usr/local/bin/kubectl "https://dl.k8s.io/release/$(curl -fsSL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" \
    && chmod +x /usr/local/bin/kubectl \
    && curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 \
    && chmod +x get_helm.sh && ./get_helm.sh && rm get_helm.sh
