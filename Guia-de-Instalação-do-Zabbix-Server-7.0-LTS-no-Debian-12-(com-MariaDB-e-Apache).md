
# Guia de Instalação do Zabbix Server 7.0 LTS no Debian 12 (com MariaDB e Apache)

Este guia detalha o processo de instalação do Zabbix Server 7.0 LTS no Debian 12 "Bookworm", utilizando MariaDB como banco de dados e Apache como servidor web. Ele incorpora as melhores práticas e correções para um ambiente Debian.

**Objetivo:** Instalar o Zabbix Server 7.0 LTS para monitoramento, acessível via `http://[IP_DO_SERVIDOR]/zabbix`.

---

## ✅ Pré-requisitos na VM Debian 12

- Sistema operacional Debian 12 "Bookworm" instalado e atualizado.
- Acesso de rede para baixar pacotes.
- Acesso de usuário com privilégios de `sudo` ou `root`.
- IP estático configurado para a VM (ex: `192.168.1.2`).

---

## 🧱 Passo 1: Atualizar o Sistema e Instalar o MariaDB Database Server

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install mariadb-server -y
```

---

## 🔒 Passo 2: Configurar o MariaDB (Segurança Inicial)

```bash
sudo mysql_secure_installation
```

- Pressione Enter para a senha do root (em uma nova instalação, não deve ter senha).
- Siga as instruções e escolha `Y` para todas as opções recomendadas.
- Defina uma senha forte para o usuário `root` do MariaDB.

---

## 🗃️ Passo 3: Criar o Banco de Dados Zabbix e Usuário Dedicado

```bash
sudo mysql -uroot -p
```

No prompt do MySQL:

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'SUA_SENHA_ZABBIX_DB';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> **Importante:** Substitua `SUA_SENHA_ZABBIX_DB` por uma senha forte. Anote-a, pois será usada nos próximos passos.

---

## 📦 Passo 4: Baixar e Instalar o Repositório Oficial do Zabbix

```bash
wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_7.0-1+debian12_all.deb
sudo dpkg -i zabbix-release_7.0-1+debian12_all.deb
sudo apt update
```

---

## 📥 Passo 5: Instalar Zabbix Server, Frontend, Agent e Dependências PHP

```bash
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-agent zabbix-sql-scripts -y
sudo apt install php-cli libapache2-mod-php8.2 php8.2-mysql php8.2-gd php8.2-xml php8.2-mbstring php8.2-bcmath php8.2-ldap -y
```

---

## 📄 Passo 6: Importar o Esquema Inicial do Banco de Dados Zabbix

```bash
cd /usr/share/zabbix-sql-scripts/mysql
sudo zcat server.sql.gz | mysql -u zabbix -p zabbix
```

Digite `SUA_SENHA_ZABBIX_DB` quando solicitado.

---

## ⚙️ Passo 7: Configurar o Arquivo do Zabbix Server

```bash
sudo vim /etc/zabbix/zabbix_server.conf
```

Edite ou adicione as seguintes linhas:

```ini
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=SUA_SENHA_ZABBIX_DB
```

---

## 🌐 Passo 8: Configurar o Apache com Alias para o Zabbix

```bash
sudo vim /etc/apache2/conf-available/zabbix-alias.conf
```

Conteúdo:

```apache
Alias /zabbix /usr/share/zabbix

<Directory "/usr/share/zabbix">
    Options FollowSymLinks
    AllowOverride None
    Require all granted

    <IfModule mod_php.c>
        php_value max_execution_time 300
        php_value memory_limit 128M
        php_value post_max_size 16M
        php_value upload_max_filesize 2M
        php_value max_input_time 300
        php_value max_input_vars 10000
        php_value date.timezone America/Sao_Paulo
    </IfModule>
</Directory>

<Directory "/usr/share/zabbix/conf">
    Require all denied
</Directory>
<Directory "/usr/share/zabbix/app">
    Require all denied
</Directory>
<Directory "/usr/share/zabbix/include">
    Require all denied
</Directory>
<Directory "/usr/share/zabbix/local">
    Require all denied
</Directory>
```

---

## 🔧 Passo 9: Habilitar Configurações e Ajustar Apache

```bash
sudo a2enmod alias
sudo a2enconf zabbix-alias.conf
sudo a2dissite 000-default.conf
```

Adicionar `ServerName`:

```bash
sudo vim /etc/apache2/apache2.conf
```

Adicione ao final:

```
ServerName 192.168.1.2
```

---

## 🔁 Passo 10: Reiniciar os Serviços

```bash
sudo systemctl restart apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
sudo systemctl start zabbix-server zabbix-agent
sudo systemctl status zabbix-server zabbix-agent apache2
```

---

## 🔐 Passo 11: Configurar o Firewall (UFW)

```bash
sudo ufw allow 80/tcp
sudo ufw allow 10050/tcp
sudo ufw allow 10051/tcp
sudo ufw enable
```

---

## 🌍 Passo 12: Acessar o Frontend do Zabbix

Abra no navegador:

```
http://192.168.1.2/zabbix
```

### Assistente de Instalação

1. **Welcome:** Escolha o idioma e clique em "Next step".
2. **Check of pre-requisites:** Todos os itens devem estar OK.
3. **Configure DB connection:**
   - Database type: MySQL
   - Host: localhost
   - Database: zabbix
   - User: zabbix
   - Password: SUA_SENHA_ZABBIX_DB
4. **Zabbix server details:** Mantenha os padrões.
5. **Pre-installation summary:** Verifique e continue.
6. **Install:** Finalize a instalação.

### Tela de Login

- **Usuário:** `Admin`
- **Senha:** `zabbix`

> ⚠️ Lembre-se: o "A" de **Admin** é maiúsculo.

---

## ✅ Finalizado!

Seu Zabbix Server está pronto e funcionando com Apache, MariaDB e monitoramento local via agente. Acesse o frontend e comece a configurar seus hosts e triggers! 🚀
