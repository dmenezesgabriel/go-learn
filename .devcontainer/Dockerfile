FROM golang:1.25-bookworm

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      zsh \
      curl \
      ca-certificates \
      sudo \
      git \
 && rm -rf /var/lib/apt/lists/*

# Install GitHub CLI
RUN mkdir -p -m 755 /etc/apt/keyrings \
 && curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
      -o /etc/apt/keyrings/githubcli-archive-keyring.gpg \
 && chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
 && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
      > /etc/apt/sources.list.d/github-cli.list \
 && apt-get update \
 && apt-get install -y --no-install-recommends gh \
 && rm -rf /var/lib/apt/lists/*

RUN useradd --create-home --shell /bin/bash --uid 1000 --gid 100 vscode \
 && echo "vscode ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/vscode \
 && chmod 0440 /etc/sudoers.d/vscode

USER vscode
ENV HOME=/home/vscode
WORKDIR /home/vscode

RUN sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended

RUN git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions \
      ${HOME}/.oh-my-zsh/custom/plugins/zsh-autosuggestions

RUN sed -i 's/^plugins=(\(.*\))/plugins=(\1 zsh-autosuggestions)/' ${HOME}/.zshrc

USER root
RUN chsh -s $(which zsh) vscode
USER vscode

RUN go install golang.org/x/tools/gopls@v0.21.0 \
 && go install golang.org/x/tools/cmd/goimports@latest \
 && go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
