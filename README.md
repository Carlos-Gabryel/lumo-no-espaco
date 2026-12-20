# Lumo no espaço

Um boneco 3D (three.js) flutuando no espaço que responde ao acelerômetro do celular.

- **Celular em pé:** Lumo flutua; incline o aparelho para guiá-lo.
- **Arraste** para girar em 3D, **pinça** para zoom, **toque** para um pulinho.
- **Celular de cabeça pra baixo:** Lumo entra em queda livre, cada vez mais rápido, e as estrelas passam voando.
- Sem sensor (computador): botão “Simular queda” ou barra de espaço.

## Instalar no celular (tela cheia)

Abra o link do GitHub Pages no celular e toque em **Decolar**.

- **Android (Chrome):** use o botão “Instalar no celular” ou o menu ⋮ → *Instalar app*. Abre em tela cheia, travado em retrato.
- **iPhone (Safari):** Compartilhar → *Adicionar à Tela de Início*. No iPhone, o acesso ao sensor é pedido ao tocar em **Decolar**.

O acelerômetro só funciona em HTTPS, o que o GitHub Pages já oferece.

## Publicar

Settings → Pages → *Deploy from a branch* → `main` / `(root)`.

Ao alterar arquivos, aumente `VERSION` em `sw.js` para os celulares que já instalaram receberem a atualização.
