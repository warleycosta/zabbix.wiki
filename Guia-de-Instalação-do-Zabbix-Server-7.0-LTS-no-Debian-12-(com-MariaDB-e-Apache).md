# Guia de Instalação do Zabbix Server 7.0 LTS no Debian 12 (com MariaDB e Apache)

Este guia detalha o processo de instalação do Zabbix Server 7.0 LTS no Debian 12 "Bookworm", utilizando MariaDB como banco de dados e Apache como servidor web. Ele incorpora as melhores práticas e correções para um ambiente Debian, permitindo acesso via `http://[IP_DO_SERVIDOR]/zabbix`.

---

### Pré-requisitos

* Sistema operacional Debian 12 "Bookworm" instalado e atualizado.
* Acesso de rede para baixar pacotes.
* Acesso de usuário com privilégios de `sudo` ou `root`.
* IP estático configurado para a VM (ex: `192.168.1.2`).

---

### Passos de Instalação

#### Passo 1: Atualizar o Sistema e Instalar o MariaDB Database Server

Comece atualizando a lista de pacotes e instalando o MariaDB.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install mariadb-server -y