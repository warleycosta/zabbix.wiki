## 1. Criar um Novo Grupo de Usuários (Melhor Prática)

O Zabbix opera com base em grupos de usuários e permissões. É melhor criar um grupo específico para notificação, em vez de usar um grupo de administradores, o que segue o princípio do menor privilégio.

1. No menu lateral, vá para **Administração > Usuários**.
2. Clique na aba **Grupos de usuários**.
3. Clique no botão **Criar grupo de usuários** no canto superior direito.
4. **Nome do grupo**: `Equipe de NOC`
5. **Status**: Mantenha como **Habilitado**.
6. Na seção **Permissões**, verifique se o novo grupo tem acesso **Read (Leitura)** aos grupos de hosts que você deseja monitorar (ex: `Linux servers`, `Windows servers`, `Network devices`).
   - Exemplo: Se o grupo de hosts do `zabbix-client-linux` for `Linux servers`, garanta que ele tenha acesso de leitura.
7. Clique no botão **Adicionar** na parte inferior.

## 2. Criar o Novo Usuário e Associá-lo ao Grupo

1. Na aba **Usuários**, clique no botão **Criar usuário**.
2. Preencha os campos:
   - **Nome de usuário**: `NOC.Monitoramento`
   - **Nome**: `NOC`
   - **Sobrenome**: `Monitoramento`
   - **Senha**: Digite e confirme uma senha forte.
3. Na seção **Grupos**, clique em **Selecionar** e escolha o grupo `Equipe de NOC`.
4. Na seção **Permissão de Frontend**, escolha **User**.
5. Vá para a aba **Mídia**.

## 3. Configurar a Mídia de Notificação para o Novo Usuário

1. Na aba **Mídia**, clique no botão **Adicionar**.
2. Configure os campos:
   - **Tipo**: `Email` (ou o tipo de mídia que você configurou).
   - **Enviar para**: `warley.lago@outlook.com`
   - **When active**: `1-7,00:00-24:00` (receber alertas a qualquer momento).
   - **Use severity**: Mantenha todas as severidades selecionadas.
3. Clique em **Adicionar** no popup.
4. Clique em **Adicionar** na parte inferior da página do usuário para salvar todas as configurações.

## 4. Verificar a Ação de Notificação

1. No menu lateral, vá para **Alertas > Ações**.
2. Selecione **Ações de trigger**.
3. Clique na ação que deseja editar (ex: `Notificação por Email - CPU Alta`).
4. Vá para a aba **Operações**.
5. Na operação existente, clique em **Editar**.
6. No campo **Enviar para grupos de usuários**:
   - Remova o grupo `Zabbix administrators`.
   - Adicione o novo grupo `Equipe de NOC`.
7. Clique em **Atualizar** no popup e depois em **Atualizar** na página principal da ação.

## 5. Teste de Validação (Importante)

1. Vá para o host monitorado (ex: `zabbix-client-linux`).
2. Simule o problema que acionará a trigger (ex: carga de CPU alta, serviço parado, etc.).
3. Vá para **Monitoramento > Incidentes** e confirme que o problema foi detectado.
4. Vá para **Alertas > Log de ações** e verifique se a notificação foi enviada para o grupo `Equipe de NOC` e para o usuário `NOC.Monitoramento`.
5. Verifique a caixa de entrada do e-mail `warley.lago@outlook.com` para confirmar o recebimento da notificação.
