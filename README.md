# 🎬 Media Stack — Servidor de Mídia Self-Hosted

Stack completa de automação de mídia rodando em **Docker** sobre **Proxmox LXC**, integrada ao **TrueNAS SCALE** via NFS/SMB e servida pelo **Jellyfin**.

---

## 🏗️ Infraestrutura

| Componente | Função | IP |
|---|---|---|
| **Proxmox VE** | Hypervisor — hospeda o LXC com os containers | — |
| **LXC Container** | Host principal do Docker Stack | `10.0.1.34` |
| **TrueNAS SCALE** | NAS com armazenamento ZFS dos arquivos de mídia | `10.0.1.X` |
| **Jellyfin** | Servidor de mídia — streaming para os clientes | — |
| **Nginx** | Reverse proxy com SSL (Let's Encrypt) | — |

---

## 📦 Serviços

| Serviço | Imagem | Porta | URL |
|---|---|---|---|
| **Radarr** | `lscr.io/linuxserver/radarr:latest` | `7878` | `https://radarr.linkjohn.com` |
| **Sonarr** | `lscr.io/linuxserver/sonarr:latest` | `8989` | `https://sonarr.linkjohn.com` |
| **Prowlarr** | `lscr.io/linuxserver/prowlarr:latest` | `9696` | `https://prowlarr.linkjohn.com` |
| **qBittorrent** | `lscr.io/linuxserver/qbittorrent:latest` | `8080` | `https://qbittorrent.linkjohn.com` |
| **FlareSolverr** | `ghcr.io/flaresolverr/flaresolverr:latest` | `8191` | Interno |

### Descrição dos serviços

- **Radarr** — Gerenciador de filmes. Monitora qualidade, busca automaticamente e organiza filmes ao completar o download.
- **Sonarr** — Gerenciador de séries, animes e desenhos. Funciona igual ao Radarr mas para episódios.
- **Prowlarr** — Gerenciador de indexers (trackers). Integra com Radarr e Sonarr via API para buscas centralizadas.
- **qBittorrent** — Cliente de torrent. Recebe as tarefas do Radarr/Sonarr e faz os downloads.
- **FlareSolverr** — Proxy que resolve desafios Cloudflare para que o Prowlarr consiga acessar determinados indexers.

---

## 🗂️ Estrutura de Armazenamento

O storage é provido pelo **TrueNAS SCALE** via dataset `storage/media`, montado em `/mnt/media` no host do Docker.

```
/mnt/media/
├── filmes/          # Filmes organizados pelo Radarr
├── series/          # Séries organizadas pelo Sonarr
├── animes/          # Animes organizados pelo Sonarr
├── desenhos/        # Desenhos animados organizados pelo Sonarr
└── downloads/       # Downloads ativos e completos do qBittorrent
```

### Datasets TrueNAS

| Dataset | Uso |
|---|---|
| `storage/media/filmes` | Acervo de filmes |
| `storage/media/series` | Acervo de séries |
| `storage/media/animes` | Acervo de animes |
| `storage/media/desenhos` | Acervo de desenhos animados |
| `storage/media/downloads` | Área de download temporária |

---

## 🔄 Fluxo de Automação

```
Usuário adiciona filme/série
        ↓
   Radarr / Sonarr
        ↓
   Prowlarr (busca nos indexers)
        ↓
   FlareSolverr (bypass Cloudflare se necessário)
        ↓
   qBittorrent (download)
        ↓
   Radarr/Sonarr detectam conclusão
        ↓
   Arquivo movido para /mnt/media/{filmes|series|animes|desenhos}
        ↓
   Jellyfin atualiza biblioteca automaticamente
```

---

## 🌐 Nginx — Reverse Proxy

O Nginx faz o proxy reverso de todos os serviços com SSL via **Let's Encrypt**. Os arquivos de configuração ficam em `nginx/`.

```
nginx/
├── radarr.conf        # radarr.linkjohn.com → 10.0.1.34:7878
├── sonarr.conf        # sonarr.linkjohn.com → 10.0.1.34:8989
├── qbittorrent.conf   # qbittorrent.linkjohn.com → 10.0.1.34:8080
└── prowlarr.conf      # prowlarr.linkjohn.com → 10.0.1.34:9696
```

Todos os serviços:
- Redirecionam HTTP → HTTPS automaticamente
- Certificados SSL gerenciados pelo Certbot (Let's Encrypt)
- `client_max_body_size 0` — sem limite de upload

---

## 🗂️ Estrutura do Repositório

```
media-stack/
├── docker-compose.yml     # Definição de todos os containers
├── nginx/                 # Configurações do Nginx (reverse proxy)
│   ├── radarr.conf
│   ├── sonarr.conf
│   ├── qbittorrent.conf
│   └── prowlarr.conf
├── .gitignore
└── README.md
```

> **Nota:** A pasta `config/` (gerada automaticamente pelos containers) não é versionada pois contém dados sensíveis como bancos de dados, chaves de API e configurações internas.

---

## 🚀 Deploy

### Pré-requisitos

- Docker e Docker Compose instalados
- Storage montado em `/mnt/media`
- Nginx instalado no host (ou em container separado)
- Certbot configurado para os domínios
- Usuário/grupo com `PUID=3002` e `PGID=3002` criados

### Subir os containers

```bash
cd /opt/media-stack
docker compose up -d
```

### Verificar status

```bash
docker compose ps
docker compose logs -f [serviço]
```

### Parar tudo

```bash
docker compose down
```

---

## ⚙️ Configuração dos Serviços

### Permissões (PUID/PGID)

Todos os containers rodam com `PUID=3002` e `PGID=3002` para que os arquivos criados no TrueNAS tenham o owner correto e as permissões de escrita funcionem.

### qBittorrent — Categorias

Configure as seguintes categorias no qBittorrent para que o Radarr e Sonarr encontrem os arquivos corretamente:

| Categoria | Save Path |
|---|---|
| `radarr` | `/mnt/media/downloads` |
| `sonarr` | `/mnt/media/downloads` |

### Prowlarr → Radarr/Sonarr

No Prowlarr, configure as apps:
- **Radarr:** `http://10.0.1.34:7878` (ou `http://radarr:7878` se na mesma rede Docker)
- **Sonarr:** `http://10.0.1.34:8989`

### FlareSolverr → Prowlarr

No Prowlarr → Settings → Indexers → FlareSolverr:
- **URL:** `http://flaresolverr:8191`
- **Tag:** `flaresolverr`

---

## 🔐 Segurança

- Todos os serviços expostos somente via HTTPS
- Sem portas abertas diretamente para a internet (tudo via Nginx)
- Certificados renovados automaticamente pelo Certbot
- Pasta `config/` com dados sensíveis fora do versionamento

---

## 📋 Rede Docker

```yaml
networks:
  media-network:
    driver: bridge
```

Todos os containers compartilham a rede `media-network`, permitindo comunicação interna por nome do container (ex: `flaresolverr:8191`).

---

## 🛠️ Tecnologias

- [Docker](https://www.docker.com/) + [Docker Compose](https://docs.docker.com/compose/)
- [LinuxServer.io](https://linuxserver.io/) — imagens otimizadas dos *arr apps
- [Radarr](https://radarr.video/) — automação de filmes
- [Sonarr](https://sonarr.tv/) — automação de séries
- [Prowlarr](https://github.com/Prowlarr/Prowlarr) — gerenciador de indexers
- [qBittorrent](https://www.qbittorrent.org/) — cliente BitTorrent
- [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) — bypass Cloudflare
- [Jellyfin](https://jellyfin.org/) — servidor de mídia
- [TrueNAS SCALE](https://www.truenas.com/truenas-scale/) — NAS com ZFS
- [Proxmox VE](https://www.proxmox.com/) — hypervisor
- [Nginx](https://nginx.org/) + [Let's Encrypt](https://letsencrypt.org/) — reverse proxy SSL
