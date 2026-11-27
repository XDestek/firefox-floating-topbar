# Firefox — Barra Superior Flutuante Compacta (`userChrome.css`)

Configuração em CSS para deixar a barra superior do Firefox flutuante, compacta e com recolhimento automático (sobreposição direta), exibindo-a ao passar o mouse, focar na barra de endereços, mover abas ou abrir menus.

## Passo a Passo de Instalação (Firefox)

1. **Ative o suporte a CSS personalizado:**
   - Digite `about:config` na barra de endereços do Firefox e pressione **Enter**.
   - Clique em **"Aceitar o risco e continuar"**.
   - Pesquise por `toolkit.legacyUserProfileCustomizations.stylesheets`.
   - Dê um duplo clique na opção para alterar o valor de `false` para **`true`**.

2. **Localize a pasta do seu perfil:**
   - Digite `about:support` na barra de endereços e pressione **Enter**.
   - Na linha **"Pasta do perfil"** (ou *"Diretório do perfil"*), clique no botão **"Abrir pasta"** (ou *"Abrir diretório"*).

3. **Crie a pasta e o arquivo:**
   - Dentro da pasta do perfil que abriu, crie uma nova pasta chamada exatamente `chrome` (tudo em minúsculo), caso ela ainda não exista.
   - Entre na pasta `chrome` e copie o arquivo [`userChrome.css`](./userChrome.css) para dentro dela.

4. **Aplique as alterações:**
   - Feche completamente o Firefox e abra-o novamente para carregar a nova interface.
