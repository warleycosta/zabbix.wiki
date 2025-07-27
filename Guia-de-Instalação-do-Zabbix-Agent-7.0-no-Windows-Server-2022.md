## Passo 1: Baixar o Pacote do Zabbix Agent

1. No seu Windows Server 2022, abra um navegador (Edge, Chrome, etc.).
2. Acesse: [https://www.zabbix.com/download_agents](https://www.zabbix.com/download_agents)
3. Na seção **Download Zabbix agent**, selecione:
   - **Zabbix agent version:** 7.0 LTS
   - **OS/Architecture:** Windows (x64 para Windows Server 2022)
   - **Package:** MSI
   - **Encryption:** No encryption (para ambientes de teste)
4. Clique em **Download** e salve o `.msi` (ex: `C:\Temp` ou `Downloads`).

## Passo 2: Executar o Instalador do Zabbix Agent

1. Localize e dê duplo clique no arquivo `.msi`.
2. Clique em **Next** na tela inicial.
3. Aceite os termos da licença e clique em **Next**.

## Passo 3: Configurar os Parâmetros da Instalação

Preencha os campos:

- **Hostname:** Nome do host no Zabbix (ex: `WinServer2022`)
- **Zabbix server IP address:** IP do seu Zabbix Server (ex: `192.168.1.2`)
- **Zabbix server port:** `10051`
- **Zabbix agent listen port:** `10050`
- **Allow service to be uninstalled:** ✅
- **Install Zabbix agent as a service:** ✅
- **Start Zabbix agent:** ✅
- **Enable PSK / Certificate based encryption:** ❌

Clique em **Next**.

## Passo 4: Selecionar o Diretório de Instalação

- Deixe o diretório padrão: `C:\Program Files\Zabbix Agent`
- Clique em **Next**

## Passo 5: Iniciar a Instalação

- Clique em **Install**
- Se o UAC solicitar permissão, clique em **Sim**
- A instalação será concluída e o agente será iniciado automaticamente.

## Passo 6: Verificar o Status do Zabbix Agent (Opcional)

1. Abra o menu Iniciar e pesquise por `services.msc`
2. Localize o serviço **Zabbix Agent**
3. Verifique:
   - **Status:** Running
   - **Startup Type:** Automatic

## Passo 7: Configurar o Firewall do Windows

1. Abra o **Windows Defender Firewall with Advanced Security**
2. Vá em **Inbound Rules** > **New Rule...**
3. Selecione **Port** > **Next**
4. Escolha **TCP** > digite `10050` > **Next**
5. Marque **Allow the connection** > **Next**
6. Selecione os perfis (Domain, Private) > **Next**
7. Nomeie a regra: `Zabbix Agent Inbound 10050` > **Finish**
