# Roteiro de Visita (PWA)

App para promotores apresentarem a loja (CKO → Lâminas → Escovas → demais categorias → MOP extras e conquistas) e para o coordenador conferir a visita.

## Recursos
- Fluxo passo a passo: Início, Ferramentas, cada categoria, Fechamento, Conferência e Resumo
- Resultado calculado automaticamente (participação x objetivo), com motivo obrigatório quando não bate
- Cronômetro da visita, tema claro/escuro e funcionamento sem internet
- Resumo com envio por WhatsApp, impressão em PDF e histórico de visitas com exportação para Excel (CSV)

## Arquivos
- `index.html` – o app
- `manifest.webmanifest` – nome, cores e ícones (permite instalar)
- `sw.js` – service worker (abre mesmo sem internet)
- `icons/` – logos do app

## Publicar no GitHub Pages
1. No GitHub, clique em **New repository** e dê um nome (ex.: `roteiro-visita`). Deixe **Public**.
2. Clique em **uploading an existing file** e envie TODOS os arquivos mantendo a pasta `icons/`.
3. Vá em **Settings → Pages**. Em **Branch**, escolha `main` e a pasta `/ (root)`. Salve.
4. Em 1 a 2 minutos o link aparece: `https://SEU-USUARIO.github.io/roteiro-visita/`

## Instalar no celular
- **Android (Chrome):** abra o link → menu ⋮ → **Instalar app** (ou **Adicionar à tela inicial**).
- **iPhone (Safari):** abra o link → botão Compartilhar → **Adicionar à Tela de Início**.

O ícone aparece na tela como um app. Os dados preenchidos ficam salvos no próprio aparelho.

## Atualizar o app
Troque o arquivo no GitHub e mude o número em `CACHE` no `sw.js` (ex.: `roteiro-visita-v4`) para os celulares receberem a versão nova.
