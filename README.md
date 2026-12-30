# Acordes — Violão

Aplicativo web estático (PWA) para consultar diagramas de acordes e campos harmônicos.

## Publicar no GitHub Pages
1. Extraia os arquivos deste pacote.
2. Envie `index.html`, `manifest.webmanifest`, `sw.js` e `icon.svg` para a raiz do repositório.
3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, selecione `main` e `/ (root)`, e salve.
5. Abra o endereço HTTPS publicado no iPhone. No Safari, toque em **Compartilhar → Adicionar à Tela de Início**.

## Observações
- O app não depende de bibliotecas ou serviços externos.
- Os diagramas são gerados localmente e usam afinação padrão E–A–D–G–B–E.
- As posições são sugestões automáticas de digitação; algumas podem ter alternativas mais confortáveis conforme o contexto musical.
- O service worker permite abrir a interface offline depois do primeiro carregamento.
