# Marcador (versão web)

Versão do Marcador para iPhone (e qualquer navegador). Funciona sem internet depois da primeira abertura; só a busca por ISBN precisa de conexão.

## Publicar no GitHub Pages

1. No GitHub, crie um repositório novo chamado `marcador-web` e marque **Public**. O GitHub Pages gratuito só funciona em repositórios públicos. Aqui não há nada sensível: seus livros ficam no celular, não no repositório.
2. Clique em **uploading an existing file**, arraste todos os arquivos desta pasta e clique em **Commit changes**.
3. Vá em **Settings → Pages**. Em **Branch**, escolha `main` e a pasta `/ (root)` e clique em **Save**.
4. Espere 1 ou 2 minutos e recarregue a página. O endereço aparece no topo: `https://SEU-USUARIO.github.io/marcador-web/`.

## Instalar no iPhone

1. Abra o endereço no **Safari**.
2. Toque em **Compartilhar** (o quadrado com a seta para cima).
3. Role e toque em **Adicionar à Tela de Início** e depois em **Adicionar**.
4. Abra sempre pelo ícone da tela de início.

## Bom saber

- Os dados ficam no iPhone, separados do app Android. Para levar os livros de um para o outro, use **Ajustes → Exportar backup** num e **Restaurar backup** no outro.
- Apagar os dados de sites do Safari apaga os livros. Faça backup de vez em quando.
- Para atualizar o app, troque o `index.html` (e o `sw.js`) no repositório. O iPhone pega a versão nova na próxima vez que abrir com internet.
