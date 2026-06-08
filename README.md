# Lista Padel Bot

Bot que entra automaticamente em listas de padel no WhatsApp.
Quando alguém posta uma lista numerada no grupo, o bot detecta a próxima vaga e envia o nome **JeJê⚡**.

**Stack:** WAHA (WhatsApp API) + N8N (automação) rodando em Docker numa VM GCP.

---

## Grupos monitorados

- `120363409187337365@g.us` — teste automa padel
- `120363385435024510@g.us` — Padel de terça

---

## Como reativar (VM já existe, só estava parada)

```bash
# 1. Ligue a VM no console GCP e anote o novo IP externo
# 2. SSH na VM
gcloud compute ssh NOME_DA_VM --zone=us-central1-a

# 3. Atualize o IP no arquivo .env
cd ~/padel
echo "VM_EXTERNAL_IP=SEU_NOVO_IP" > .env

# 4. Suba os containers
docker compose up -d

# 5. Verifique se o WAHA ainda está conectado
# Acesse http://SEU_IP:3000 — se estiver WORKING, pronto.
# Se estiver STOPPED, escaneie o QR code novamente.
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

# Criar swap (necessário para o WAHA não travar)
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=100' | sudo tee -a /etc/sysctl.conf
echo 'vm.overcommit_memory=1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# Abrir portas no firewall da VM
sudo iptables -I INPUT -p tcp --dport 3000 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 5678 -j ACCEPT
sudo apt-get install -y iptables-persistent
sudo netfilter-persistent save
```

### 3. Clonar o repositório e configurar

```bash
git clone https://github.com/SEU_USUARIO/SEU_REPO.git ~/padel
cd ~/padel
cp .env.example .env
nano .env  # coloque o IP externo da VM
```

### 4. Subir os containers

```bash
# Primeiro sobe só o WAHA para conectar o WhatsApp
docker compose up -d waha

# Acesse http://SEU_IP:3000
# Vá em Sessions → default → Start → escaneie o QR code com o WhatsApp

# Depois sobe o N8N
docker compose up -d n8n
```

### 5. Importar o workflow no N8N

1. Acesse `http://SEU_IP:5678` e crie sua conta
2. Vá em **Workflows → Add Workflow → Import from file**
3. Importe o arquivo `n8n-workflow.json` deste repositório
4. Ative o workflow (toggle no canto superior direito)

---

## Como desativar (pausar sem perder dados)

```bash
# Para os containers mas mantém os volumes (sessão WhatsApp e workflow salvos)
docker compose down

# Para desligar a VM pelo terminal GCP:
# Compute Engine → VM instances → Stop
```

> ⚠️ Se **deletar** os volumes Docker (`docker compose down -v`), perde a sessão do WhatsApp e precisará escanear o QR code novamente.
> ⚠️ Se **parar a VM** no GCP, o IP externo muda quando religar. Atualize o `.env` e o `WEBHOOK_URL` do N8N.

---

## Credenciais padrão

| Serviço | Usuário | Senha / Key |
|---------|---------|-------------|
| N8N | admin | admin123 |
| WAHA API | — | waha-api-key-123 |

---

## Infraestrutura atual (GCP)

- **VM:** e2-medium, us-central1-a, Ubuntu 22.04
- **IP atual:** 35.255.166.165 *(muda se a VM for parada)*
- **N8N Workflow ID:** `JnQOs7OBTaPIuENq`
