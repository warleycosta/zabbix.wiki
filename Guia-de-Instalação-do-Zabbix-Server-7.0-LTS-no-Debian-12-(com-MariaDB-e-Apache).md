Guia de Instalação do Zabbix Server 7.0 LTS no Debian 12 (com MariaDB e Apache)
Este guia detalha o processo de instalação do Zabbix Server 7.0 LTS no Debian 12 "Bookworm", utilizando MariaDB como banco de dados e Apache como servidor web. Ele incorpora as melhores práticas e correções para um ambiente Debian, permitindo acesso via http://[IP_DO_SERVIDOR]/zabbix.

Pré-requisitos
Sistema operacional Debian 12 "Bookworm" instalado e atualizado.

Acesso de rede para baixar pacotes.

Acesso de usuário com privilégios de sudo ou root.

IP estático configurado para a VM (ex: 192.168.1.2).

Passos de Instalação
Passo 1: Atualizar o Sistema e Instalar o MariaDB Database Server
Comece atualizando a lista de pacotes e instalando o MariaDB.

Bash

sudo apt update && sudo apt upgrade -y
sudo apt install mariadb-server -y
Passo 2: Configurar o MariaDB (Segurança Inicial)
Execute o script de segurança inicial do MariaDB para definir a senha do usuário root do banco de dados e remover configurações inseguras.

Bash

sudo mysql_secure_installation
Pressione Enter para a senha do root (se for uma nova instalação, não deve ter senha).

Siga as instruções, respondendo Y (Yes) para as perguntas, especialmente para definir uma senha forte para o usuário root do MariaDB.

Passo 3: Criar o Banco de Dados Zabbix e Usuário Dedicado
Acesse o cliente MySQL como root e crie o banco de dados e um usuário específico para o Zabbix.

Bash

sudo mysql -uroot -p
# Digite a senha do root do MySQL/MariaDB que você definiu no Passo 2

# Dentro do prompt do MySQL, execute os seguintes comandos:
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'SUA_SENHA_ZABBIX_DB'; # <-- SUBSTITUA POR UMA SENHA FORTE
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
FLUSH PRIVILEGES;
EXIT;
Importante: Anote a SUA_SENHA_ZABBIX_DB, você precisará dela nos próximos passos.

Passo 4: Baixar e Instalar o Repositório Oficial do Zabbix
Adicione o repositório Zabbix para a versão 7.0 LTS no Debian 12.

Bash

wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_7.0-1+debian12_all.deb
sudo dpkg -i zabbix-release_7.0-1+debian12_all.deb
sudo apt update
Passo 5: Instalar os Pacotes do Zabbix Server, Frontend, Agent e Dependências PHP
Instale todos os componentes necessários do Zabbix e as extensões PHP exigidas pelo Frontend.

Bash

`sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-agent zabbix-sql-scripts -y`
`sudo apt install php-cli libapache2-mod-php8.2 php8.2-mysql php8.2-gd php8.2-xml php8.2-mbstring php8.2-bcmath php8.2-ldap -y`
Passo 6: Importar o Esquema Inicial do Banco de Dados Zabbix
Os scripts SQL para criar o esquema do banco de dados são instalados com o pacote zabbix-sql-scripts. Eles precisam ser importados.

Bash

cd /usr/share/zabbix-sql-scripts/mysql

# Importar o esquema principal (estrutura do banco de dados)
sudo zcat server.sql.gz | mysql -u zabbix -p zabbix
# Digite SUA_SENHA_ZABBIX_DB quando solicitado
Nota: Para o Zabbix 7.0 no Debian, o server.sql.gz geralmente contém o esquema completo, incluindo dados iniciais e imagens.

Passo 7: Configurar o Arquivo de Configuração do Zabbix Server
Edite o arquivo principal de configuração do Zabbix Server para que ele se conecte ao seu banco de dados.

Vim Script

sudo vim /etc/zabbix/zabbix_server.conf
Encontre e edite as seguintes linhas (remova o # se estiverem comentadas):

DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=SUA_SENHA_ZABBIX_DB  # <-- SUBSTITUA PELA SENHA QUE VOCÊ DEFINIU NO PASSO 3
Salve e feche o arquivo no Vim (:wq).

Passo 8: Configurar o Apache para o Zabbix Frontend (usando Alias)
Crie um arquivo de configuração de Alias para o Zabbix no Apache para que ele seja acessível via /zabbix.

Vim Script

sudo vim /etc/apache2/conf-available/zabbix-alias.conf
Cole o seguinte conteúdo:

Apache

# Configuração para o Zabbix Frontend via Alias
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
        php_value date.timezone America/Sao_Paulo # <-- Ajuste o fuso horário da sua região
    </IfModule>
</Directory>

# Proibir acesso direto a diretórios sensíveis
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
Salve e feche o arquivo no Vim (:wq).

Passo 9: Habilitar Módulos, Configurações e Ajustar Apache Globalmente
Bash

# Habilita o módulo Alias (se já não estiver)
sudo a2enmod alias

# Habilita o módulo PHP (se já não estiver)
sudo a2enmod php8.2

# Habilita o módulo rewrite (útil para o Zabbix)
sudo a2enmod rewrite

# Habilita a configuração do Alias do Zabbix que acabamos de criar
sudo a2enconf zabbix-alias.conf

# Desabilita o site padrão do Apache para evitar conflitos na raiz (http://IP/)
sudo a2dissite 000-default.conf

# Adicionar ServerName global para suprimir avisos do Apache
sudo vim /etc/apache2/apache2.conf
# No final do arquivo, adicione:
ServerName 192.168.1.2 # <-- Substitua pelo IP da sua VM Debian
# Salve e feche.
Passo 10: Reiniciar os Serviços do Apache, Zabbix Server e Zabbix Agent
Bash

# Reiniciar o Apache para aplicar as novas configurações
sudo systemctl restart apache2

# Habilitar e iniciar os serviços do Zabbix
sudo systemctl enable zabbix-server zabbix-agent apache2
sudo systemctl start zabbix-server zabbix-agent

# Verificar o status dos serviços
sudo systemctl status zabbix-server zabbix-agent apache2
Confirme que todos os serviços estão active (running).

Passo 11: Configurar o Firewall (UFW)
Abra as portas necessárias no firewall (se o UFW estiver ativo).

Bash

sudo ufw allow 80/tcp    # Para acesso HTTP ao frontend Zabbix
sudo ufw allow 10050/tcp # Porta padrão para Zabbix Agent (passive checks)
sudo ufw allow 10051/tcp # Porta padrão para Zabbix Server (active checks e comunicação com agents/proxies)
sudo ufw enable          # Habilita o firewall (se não estiver habilitado)
Confirme com Y se solicitado.

Passo 12: Acessar o Zabbix Frontend via Navegador e Finalizar Instalação Web
Abra um navegador web e acesse o endereço IP da sua VM Debian seguido de /zabbix:

http://192.168.1.2/zabbix

Você deverá ver a tela de boas-vindas do Zabbix Frontend. Siga o assistente de instalação:

Welcome: Selecione o idioma e clique em "Next step".

Check of pre-requisites: Verifique se todos os pré-requisitos estão "OK".

Configure DB connection:

Database type: MySQL

Database host: localhost

Database name: zabbix

Database user: zabbix

Database password: SUA_SENHA_ZABBIX_DB (a senha que você definiu no Passo 3)

Clique em "Next step".

Zabbix server details: Deixe os valores padrão, a menos que você tenha um nome de host ou porta diferente para o seu Zabbix Server. Clique em "Next step".

Pre-installation summary: Revise as configurações. Clique em "Next step".

Install: A instalação será finalizada.

Após a instalação, a tela de login aparecerá. As credenciais padrão são:

Usuário: Admin

Senha: zabbix (Note que o A de Admin é maiúsculo)
