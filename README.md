# Configuração Completa do Servidor WhatsApp API

Este repositório contém todas as configurações de Docker Compose e Nginx para os serviços de WhatsApp API deste servidor.

## ⚠️ Aviso de Segurança

- **NUNCA** commit valores reais no repositório
- Use variáveis de ambiente (`.env`)
- O arquivo `.env.example` serve como template

## Serviços Incluídos

| Serviço | Porta | Domínio |
|---------|-------|---------|
| Chatwoot | 3000 | chat.seudominio.com |
| Evolution API | 8080 | evolution.seudominio.com |
| Evolution Go | 8081 | evo-go.seudominio.com |
| WAHA | 3001 | waha.seudominio.com |
| N8N | 5678 | n8n.seudominio.com |
| Portainer | 9000 | portainer.seudominio.com |

## Como Usar

### 1. Clone o Repositório

```bash
git clone https://github.com/fqueta/server-config-whatsapp-api.git
cd server-config-whatsapp-api
```

### 2. Configure as Variáveis de Ambiente

```bash
# Copie o exemplo
cp .env.example .env

# Edite com suas senhas
nano .env
```

### 3. Configure o DNS

Crie os registros DNS (A) apontando para o IP do seu servidor:
- `chat.seudominio.com` → IP
- `evolution.seudominio.com` → IP
- `evo-go.seudominio.com` → IP
- `waha.seudominio.com` → IP
- `n8n.seudominio.com` → IP
- `portainer.seudominio.com` → IP

### 4. Configure o Nginx

```bash
# Copie as configurações
sudo cp nginx/* /etc/nginx/sites-available/

# Crie os links simbólicos
sudo ln -sf /etc/nginx/sites-available/chatwoot /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/evolution-api /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/evo-go /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/waha /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/n8n /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/portainer /etc/nginx/sites-enabled/

# Teste e recarregue
sudo nginx -t
sudo nginx -s reload
```

### 5. Gere o Secret Key para Chatwoot

```bash
# Gere uma nova chave
openssl rand -base64 64
```

Cole o valor no `.env` como `SECRET_KEY_BASE`.

### 6. Inicie os Serviços

```bash
# Evolution Go
cd docker-compose
docker compose -f evolution-go.yml up -d

# WAHA
docker compose -f waha.yml up -d

# Chatwoot
docker compose -f chatwoot.yml up -d

# N8N
docker compose -f n8n.yml up -d

# Evolution API
docker compose -f evolution-api.yml up -d
```

### 7. Configure o SSL (Certbot)

```bash
# Para cada domínio
sudo certbot --nginx -d chat.seudominio.com
sudo certbot --nginx -d evolution.seudominio.com
sudo certbot --nginx -d evo-go.seudominio.com
sudo certbot --nginx -d waha.seudominio.com
sudo certbot --nginx -d n8n.seudominio.com
sudo certbot --nginx -d portainer.seudominio.com
```

## Variáveis de Ambiente

| Variável | Descrição |
|----------|------------|
| `POSTGRES_PASSWORD` | Senha do PostgreSQL |
| `REDIS_PASSWORD` | Senha do Redis |
| `GLOBAL_API_KEY` | Key do Evolution Go |
| `WAHA_API_KEY` | Key do WAHA |
| `WAHA_PASSWORD` | Senha do dashboard WAHA |
| `EVOLUTION_API_KEY` | Key da Evolution API |
| `SECRET_KEY_BASE` | Chave secreta do Chatwoot |
| `SMTP_PASSWORD` | Senha do email SMTP |
| `N8N_PASSWORD` | Senha do N8N |
| `N8N_TOKEN` | Token inicial do N8N |

## Estrutura do Projeto

```
├── docker-compose/
│   ├── chatwoot.yml
│   ├── evolution-api.yml
│   ├── evolution-go.yml
│   ├── n8n.yml
│   └── waha.yml
├── nginx/
│   ├── chatwoot
│   ├── evolution-api
│   ├── evo-go
│   ├── n8n
│   ├── portainer
│   └── waha
├── .env.example
└── README.md
```

## Notas

- As senhas padrão do N8N são fracas - altere imediatamente após o primeiro acesso
- O Chatwoot usa PostgreSQL externo - certifique-se de ter um banco configurado
- A Evolution API pode usar o mesmo banco do Chatwoot