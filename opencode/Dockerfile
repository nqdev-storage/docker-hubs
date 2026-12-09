# Sử dụng image opencode làm base image
# https://github.com/anomalyco/opencode/pkgs/container/opencode
# FROM ghcr.io/anomalyco/opencode:1.17.18
# FROM ghcr.io/anomalyco/opencode:1.18.33
FROM ghcr.io/anomalyco/opencode:2.4.5

ARG IMAGE_VERSION
LABEL version="${IMAGE_VERSION}" \
  title="OpenCode v2" \
  description="Docker image for anomalyco/opencode with additional tools and configurations"

# Set environment variables
ENV TZ=Asia/Ho_Chi_Minh \
  NODE_ENV=production \
  NPM_CONFIG_LOGLEVEL=error

# Fix: Polyfill crypto.randomUUID for compatibility with isolated JS contexts (upload/context)
COPY ./opencode/preload/ /opt/opencode-preload/
ENV NODE_OPTIONS="--require /opt/opencode-preload/index.js"

# Cập nhật và cài đặt các công cụ cần thiết (Git, Python, pip)
RUN apk update && \
  apk add --no-cache \
  python3 \
  python3-dev \
  py3-pip \
  git \
  bash \
  util-linux \
  coreutils \
  curl \
  chromium \
  nodejs \
  npm && \
  rm -rf /var/cache/apk/*

# đảm bảo shell tồn tại
RUN ln -sf /bin/bash /bin/sh

# Cài RTK (Rust Token Killer) - bản musl cho Alpine; pin version để build lặp lại được
# [nqdev] Chỉ cài binary: compose mount ./data/oc-config đè /root/.config/opencode nên plugin phải init lúc runtime (xem README)
ARG RTK_VERSION=1.3.0
RUN ARCH="$(uname -m)" && \
  curl -fsSL "https://github.com/rtk-ai/rtk/releases/download/v${RTK_VERSION}/rtk-${ARCH}-unknown-linux-musl.tar.gz" \
  | tar -xz -C /usr/local/bin rtk && \
  rtk --version

# Cài Playwright MCP globally (optional nhưng giúp cache nhanh hơn)
# RUN npm install -g @playwright/mcp@latest

# Tạo thư mục config opencode (tuỳ image thực tế)
RUN mkdir -p /root/.config/opencode

# Ghi file MCP config
RUN cat <<EOF > /root/.config/opencode/mcp.json
{
  "playwright": {
    "type": "local",
    "enabled": true,
    "command": [
      "npx",
      "-y",
      "@playwright/mcp@latest",
      "--browser=chromium",
      "--headless",
      "--caps=network,storage,testing,vision,devtools"
    ]
  }
}
EOF

# Kiểm tra version (debug build time)
RUN node --version && npm --version && python3 --version && git --version

# Đảm bảo lệnh 'opencode' được gọi khi container chạy
ENTRYPOINT ["opencode"]
