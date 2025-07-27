
# Guia de Instalação do Zabbix Agent 7.0 no Debian 12

---

## 🧱 Passo 1: Atualizar o Sistema

Atualize a lista de pacotes no seu servidor cliente Debian 12.

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 📦 Passo 2: Baixar e Instalar o Repositório Oficial do Zabbix Agent

Adicione o repositório Zabbix para a versão 7.0 LTS no Debian 12.

```bash
wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_7.0-1+debian12_all.deb
sudo dpkg -i zabbix-release_7.0-1+debian12_all.deb
sudo apt update
```

---

## 📥 Passo 3: Instalar o Pacote do Zabbix Agent

Instale o pacote `zabbix-agent`.

```bash
sudo apt install zabbix-agent -y
```

---

## ⚙️ Passo 4: Configurar o Arquivo de Configuração do Zabbix Agent

Edite o arquivo principal de configuração:

```bash
sudo vim /etc/zabbix/zabbix_agentd.conf
```

Atualize ou adicione as seguintes linhas:

```ini
Server=IP_DO_SEU_ZABBIX_SERVER          # Ex: Server=192.168.1.2
ServerActive=IP_DO_SEU_ZABBIX_SERVER:10051  # Ex: ServerActive=192.168.1.2:10051
Hostname=debian-client                  # Ou o hostname real da sua VM (Ex: ServidorWeb01)
```

Salve e feche o arquivo (`:wq` no Vim).

---

## 🔁 Passo 5: Reiniciar o Serviço do Zabbix Agent

Reinicie o serviço para aplicar as mudanças:

```bash
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent
```

---

## 📈 Passo 6: Verificar o Status do Zabbix Agent

Confira se o serviço está rodando corretamente:

```bash
sudo systemctl status zabbix-agent
```

Você deve ver algo como: `Active: active (running)`

---

## 🔐 Passo 7: Configurar o Firewall no Cliente Debian 12 (UFW)

Se estiver usando o UFW, permita o tráfego do Zabbix Server:

```bash
sudo ufw allow from IP_DO_SEU_ZABBIX_SERVER to any port 10050 proto tcp
# Exemplo:
sudo ufw allow from 192.168.1.2 to any port 10050 proto tcp

sudo ufw enable
```

> 💡 Nota: A porta `10051` não precisa ser liberada no cliente, pois a conexão é iniciada pelo agente (saída).
