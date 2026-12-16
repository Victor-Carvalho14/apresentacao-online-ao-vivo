# Apresentação Online ao Vivo

Sistema de apresentação online onde **somente 1 pessoa cria a sala** e apresenta, e os demais computadores acompanham ao vivo.

## Como funciona

- **Apresentador:** abre o site, clica em **“Criar sala e apresentar”**, recebe um código de 6 caracteres, faz upload de fotos, PDF, vídeo, áudio, texto e outros arquivos (até 80 MB cada), organiza a ordem arrastando ou com as setas e apresenta em tela cheia.
- **Espectadores:** abrem o mesmo site, digitam nome + código da sala e acompanham em modo somente-leitura: item atual, movimento da seta/cursor, scroll, zoom, cliques e play/pause de vídeo/áudio — tudo ao vivo.
- Quem entra no meio da apresentação recebe os arquivos e o estado atual automaticamente.

## Tecnologia

- Página única (`index.html`), sem login e sem servidor de arquivos.
- Conexão direta entre os computadores via WebRTC (PeerJS): os arquivos vão do computador do apresentador direto para os espectadores.
- A sala existe enquanto o apresentador mantiver a página aberta.
- Hospedado no GitHub Pages.
