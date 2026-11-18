# 🚀 Instalação & Docker Compose Completo

> **GUIA OPERACIONAL DE DEPLOYMENT, INICIALIZAÇÃO TÁTICA E PRIMEIRO PROVISIONAMENTO**

---

## 💻 Requisitos de Hardware Homologados

O **Nexus N.O.M.A.D.** foi otimizado para rodar com alta eficiência tanto em notebooks antigos e mini-PCs portáteis quanto em servidores dedicados:

| Perfil de Uso | Processador | Memória RAM | Armazenamento Recomendado | Casos de Uso Típicos |
| :--- | :--- | :--- | :--- | :--- |
| **Mínimo (Sobrevivência)** | x86_64 Dual-Core (Intel Celeron / Core 2 Duo) | 4 GB | 64 GB SSD | Wikipédia essencial, mapas regionais e utilitários básicos. |
| **Recomendado (Homelab)** | x86_64 Quad-Core (Intel Core i5 / Ryzen 5) | 8 a 16 GB | 500 GB a 2 TB (SSD + HD Secundário) | Wikipédia integral com imagens, Kolibri, dezenas de apps e servidor Samba. |
| **Com IA & RAG Local** | x86_64 Hexa-Core+ (Ryzen 7 / Core i7) | 16 a 32 GB+ | 1 TB NVMe (+ GPU NVIDIA/AMD opcional) | Modelos de linguagem locais no Ollama, indexação vetorial Qdrant e Open WebUI. |

> [!TIP]
> **Aceleração Externa com GPU na Rede Local:** Se o seu servidor N.O.M.A.D. não possui placa de vídeo dedicada, você pode rodar a IA apontando para o seu computador principal (ex: PC gamer com NVIDIA RTX 5060) via rede local sem qualquer complicação. Veja o capítulo [[Aceleracao-IA-com-GPU-Externa]].

---

## 🛠️ Métodos de Instalação do N.O.M.A.D.

### Método 1: Instalação Automática em 1 Comando (Linux Debian 12/13 ou Ubuntu)

Se você estiver configurando um servidor Linux dedicado recém-formatado, execute o instalador oficial:

```bash
sudo apt-get update && sudo apt-get install -y curl && \
curl -fsSL https://raw.githubusercontent.com/ONeithan/Nexus-Nomad/main/install/install_nomad.sh -o install_nomad.sh && \
sudo bash install_nomad.sh
```

O script instala automaticamente o Docker Engine, Docker Compose, cria a estrutura de diretórios em `/opt/project-nomad/storage` e inicia todos os contêineres essenciais.

---

### Método 2: Instalação Manual com Docker Compose (Stack Completa)

Crie a pasta de trabalho e o arquivo `docker-compose.yml`:

```bash
mkdir -p /opt/project-nomad && cd /opt/project-nomad
nano docker-compose.yml
```

Cole a configuração da stack completa do N.O.M.A.D.:

```yaml
version: '3.8'

services:
  nomad_admin:
    image: ghcr.io/oneithan/nexus-nomad:latest
    container_name: nomad_admin
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /opt/project-nomad/storage:/app/storage
      - /mnt:/mnt
      - /media:/media
      - nomad-update-shared:/app/update-shared
    environment:
      - NODE_ENV=production
      - PORT=8080
      - HOST=0.0.0.0
      - APP_KEY=nomad_secret_military_key_security_32_chars
      - DB_HOST=mysql
      - DB_PORT=3306
      - DB_USER=nomad_user
      - DB_PASSWORD=nomad_secure_password
      - DB_DATABASE=nomad
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - NOMAD_STORAGE_PATH=/opt/project-nomad/storage
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_healthy

  mysql:
    image: mysql:8.0
    container_name: nomad_mysql
    restart: unless-stopped
    environment:
      - MYSQL_ROOT_PASSWORD=nomad_root_secure
      - MYSQL_DATABASE=nomad
      - MYSQL_USER=nomad_user
      - MYSQL_PASSWORD=nomad_secure_password
    volumes:
      - /opt/project-nomad/mysql:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: nomad_redis
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  dozzle:
    image: amir20/dozzle:v10.0
    container_name: nomad_dozzle
    restart: unless-stopped
    ports:
      - "9999:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - DOZZLE_ENABLE_ACTIONS=false
      - DOZZLE_ENABLE_SHELL=false

volumes:
  nomad-update-shared:
```

Inicie os serviços em segundo plano:

```bash
docker compose up -d
```

Acesse o sistema no navegador:
```text
http://localhost:8080   (ou http://IP-DO-SERVIDOR:8080)
```
