Este guia mostra como habilitar notificações por e-mail no Zabbix usando uma conta Gmail com **Senha de Aplicativo**, de acordo com as políticas recentes do Google.

---

## 🛡️ Etapa 1: Gerar Senha de Aplicativo no Gmail

> A partir de 30/09/2024, o Google deixou de permitir login por usuário e senha em apps de terceiros. Por isso, utilizaremos **senhas de aplicativo**.

1. Acesse: [https://myaccount.google.com](https://myaccount.google.com)
2. Faça login com sua conta do Gmail.
3. No menu lateral esquerdo, clique em **Segurança**.
4. Em “Login no Google”, localize **Senhas de app** (só aparece se a verificação em duas etapas estiver ativada).
5. Clique em **Selecionar app** → escolha “Outro (nome personalizado)” e digite `Zabbix`.
6. Clique em **Gerar**.
7. Copie a senha gerada de 16 caracteres.
8. Clique em **Concluído**.

---

## 🛠️ Etapa 2: Configurar o Tipo de Mídia no Zabbix

> Agora, vamos configurar o Zabbix para enviar e-mails através da conta Gmail.

1. Acesse a interface web do Zabbix com usuário administrador.
2. Vá até **Administração > Tipos de mídia** (ou **Alertas > Media types** no Zabbix 7.0+).
3. Clique em **Criar tipo de mídia** ou edite o tipo “Gmail” se já existir.
4. Preencha os campos:

   - **Nome**: Gmail
   - **Tipo**: E-mail
   - **SMTP server**: `smtp.gmail.com`
   - **SMTP server port**: `587`
   - **SMTP helo**: `gmail.com`
   - **SMTP email**: seu-email@gmail.com
   - **Authentication**: Sim
   - **Username**: seu-email@gmail.com
   - **Password**: (cole a senha de aplicativo de 16 caracteres)
   - **Connection security**: STARTTLS

5. Marque a opção **Habilitado**.
6. Clique em **Atualizar**.

---

## ✅ Etapa 3: Testar o Tipo de Mídia

1. Ainda na tela de Tipos de Mídia, clique em **Testar** à direita da linha do Gmail.
2. Insira um endereço de e-mail válido e clique em **Testar**.
3. Verifique se o e-mail de teste chegou corretamente.

---

Após essa configuração, você poderá utilizar esse tipo de mídia ao criar ou editar usuários para receber notificações por e-mail.

Ref: https://infotechys-com.translate.goog/gmail-notifications-in-zabbix/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc