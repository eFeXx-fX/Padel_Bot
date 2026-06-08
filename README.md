# Lista Padel Bot

Bot que entra automaticamente em listas de padel no WhatsApp.
Quando alguém posta uma lista numerada no grupo, o bot detecta a próxima vaga e envia o nome **JeJê⚡**.

**Stack:** WAHA (WhatsApp API) + N8N (automação) rodando em Docker numa VM GCP.

> **Segredos e credenciais:** cada instalação deste projeto deve ter um documento local chamado `Secreto.md` (nunca commitado) com todas as credenciais, IPs e chaves de acesso. Crie (o consulte caso já tenha criado) esse documento para obter os valores do seu `.env`.

---

## Grupos monitorados

- `120363409187337365@g.us` — teste automa padel
- `120363385435024510@g.us` — Padel de terça

---

## Configuração inicial (.env)

Copie o `.env.example` para `.env` e preencha com os valores do seu `Secreto.md`:

```bash
cp .env.example .env
nano .env
```

---

## Como reativar (VM já existe, só estava parada)

```bash
# 1. Ligue a VM no console GCP e anote o novo IP externo
# 2. SSH na VM
gcloud compute ssh NOME_DA_VM --zone=us-central1-a

# 3. Atualize o IP no .env
cd ~/padel
nano .env  # atualize VM_EXTERNAL_IP com o novo IP

# 4. Suba os containers
docker compose up -d

# 5. Verifique o WAHA em http://SEU_IP:3000
#    Se estiver WORKING: pronto.
#    Se estiver STOPPED: escaneie o QR code novamente.
```

---

## Como duplicar (novo servidor do zero)

### 1. Criar VM no GCP
- Tipo: `e2-medium` (4GB RAM — mínimo para o WAHA com WEBJS)
- OS: Ubuntu 22.04
- Disco: 30GB
- Firewall: liberar portas TCP 3000 e 5678

### 2. Configurar a VM

```bash
# Instalar Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker

# Criar swap
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=100' | sudo tee -a /etc/sysctl.conf
echo 'vm.overcommit_memory=1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# Abrir portas
sudo iptables -I INPUT -p tcp --dport 3000 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 5678 -j ACCEPT
sudo apt-get install -y iptables-persistent
sudo netfilter-persistent save
```

### 3. Clonar e configurar

```bash
git clone https://github.com/eFeXx-fX/Padel_Bot.git ~/padel
cd ~/padel
cp .env.example .env
nano .env  # preencha com os valores do Secreto.md
```

### 4. Subir os containers

```bash
# Primeiro sobe só o WAHA para conectar o WhatsApp
docker compose up -d waha

# Acesse http://SEU_IP:3000 → Sessions → default → Start → escaneie o QR code

# Depois sobe o N8N
docker compose up -d n8n
```

### 5. Importar o workflow no N8N

1. Acesse `http://SEU_IP:5678` e crie sua conta
2. Vá em **Workflows → Add Workflow → Import from file**
3. Importe o arquivo `n8n-workflow.json`
4. Abra o nó **Envia Nome** e atualize o valor do header `X-Api-Key` com a `WAHA_API_KEY` do seu `.env`
5. Ative o workflow (toggle no canto superior direito)

---

## Como desativar (pausar sem perder dados)

```bash
# Para os containers mas mantém os volumes (sessão WhatsApp e workflow salvos)
docker compose down
```

> ⚠️ `docker compose down -v` apaga os volumes — perde a sessão do WhatsApp.
> ⚠️ Parar a VM no GCP muda o IP externo. Atualize o `.env` quando religar.
