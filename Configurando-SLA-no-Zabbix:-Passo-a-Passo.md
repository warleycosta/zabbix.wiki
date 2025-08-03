## Passo 1: Preparar o Host e a Trigger no Zabbix

Verifique se o seu host (no exemplo, um host que simula um link de acesso) e a trigger que você usará para monitorar a disponibilidade estão configurados corretamente.

É crucial que a trigger tenha uma **tag de problema**. No exemplo, a tag `disponibilidade` com o valor `link` é usada. Essa tag será a chave para conectar a trigger ao serviço.

---

## Passo 2: Criar o Serviço Pai

1. Acesse **Serviços** no Zabbix.
2. Clique em **Modo editar** e depois em **Criar serviço**.
3. Dê um nome ao serviço (ex: `P link de acesso`).
4. Em **Regra de cálculo de status**, selecione **O mais crítico dos serviços filho**.
5. Adicione uma **etiqueta (tag)** do serviço para o SLA. No vídeo, foi usado `link` com o valor `acesso`.
6. Salve o serviço.

---

## Passo 3: Criar o Serviço Filho

1. Dentro do serviço pai que você acabou de criar, clique no ícone **"+"** e selecione **Adicionar um serviço**.
2. Nomeie o serviço filho (ex: `Disponibilidade`).
3. Em **Tag de problema**, adicione a tag que você configurou na sua trigger (no exemplo, `disponibilidade` com o valor `link`).
4. Salve o serviço filho.

---

## Passo 4: Configurar a Regra de SLA

1. No menu **Serviços**, vá para **SLA**.
2. Clique em **Criar SLA**.
3. Dê um nome ao SLA e defina o **SLO** (meta de disponibilidade, como `99.3`).
4. Escolha o **Período de relatório** e o **horário de monitoramento**.
5. Em **Etiqueta de serviço**, adicione a mesma etiqueta que você criou para o serviço pai (no exemplo, `link` com valor `acesso`).
6. Adicione a regra de SLA.

---

## Passo 5: Visualizar o Relatório de SLA

Após a configuração, você pode verificar o status do SLA em **Relatório SLA** no menu **Serviços**.

O relatório exibirá:

- A **disponibilidade medida**
- O **SLO definido**
- O **Error Budget** restante

🔗 [Vídeo de referência no YouTube](https://www.youtube.com/watch?v=NvDZ6cNhUPk)