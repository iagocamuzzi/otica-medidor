# Medidor DNP e Altura

Web app para medir **DNP (OD/OE)**, **DP** e **altura de montagem** para lentes multifocais a partir de uma foto do cliente usando a armação. Feito para o celular e instalável como app (PWA).

As medidas são **automáticas**: o MediaPipe Face Mesh (carregado do jsDelivr) localiza as íris; o app refina o centro pelo contorno do limbo e traça o aro da armação (base, borda nasal e borda temporal de cada lente) por programação dinâmica sobre as bordas da imagem. A escala vem de 2 × A + ponte (medidas da haste). Todos os pontos continuam ajustáveis à mão.

Requer internet no primeiro uso para baixar o modelo (~10 MB); depois fica em cache.

## Publicar no GitHub Pages (teste)

1. Crie um repositório no GitHub (ex.: `otica-medidor`). Para usar o GitHub Pages no plano gratuito, o repositório precisa ser **público**.
2. Envie os arquivos desta pasta para a branch `main`:
   ```bash
   git init
   git add .
   git commit -m "Versão inicial do medidor"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/otica-medidor.git
   git push -u origin main
   ```
   Sem usar o terminal: no repositório, clique em **Add file → Upload files** e arraste todos os arquivos e a pasta `icons`.
3. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, escolha `main` e a pasta `/ (root)`, depois clique em **Save**.
4. Em 1–2 minutos o app estará em `https://SEU-USUARIO.github.io/otica-medidor/`.

## Instalar no celular

- **Android (Chrome):** abra o link → menu ⋮ → **Instalar app** (ou "Adicionar à tela inicial").
- **iPhone (Safari):** abra o link → botão Compartilhar → **Adicionar à Tela de Início**.

Depois de aberto uma vez, o app funciona também sem internet.

## Atualizar uma versão

1. Edite os arquivos e faça o `git push` de novo.
2. Em `sw.js`, aumente `VERSION` (ex.: `medidor-v2`) para que os celulares baixem a versão nova.

## Estrutura

| Arquivo | Função |
|---|---|
| `index.html` | O app inteiro (interface, marcação dos pontos e cálculos) |
| `manifest.webmanifest` | Nome, ícones e cores para instalar como app |
| `sw.js` | Service worker: cache para uso offline |
| `icons/` | Ícones do app |
| `.nojekyll` | Faz o GitHub Pages servir os arquivos sem processamento |

## Como as medidas são calculadas

- **Escala (px/mm):** distância entre Ref. 1 e Ref. 2 ÷ medida conhecida (medida A da lente ou cartão de 85,6 mm).
- **Eixo horizontal:** linha entre as bases OD e OE (se não houver, usa a linha entre as pupilas). Assim a inclinação da cabeça é compensada.
- **DNP:** distância horizontal do centro da ponte até cada pupila.
- **Altura:** distância vertical da pupila até a linha da base da lente.
- **Correção para longe (opcional):** DNP longe = DNP medida × (D + 27) ÷ D, sendo D a distância da câmera à armação em mm e 27 mm a distância do centro de rotação do olho ao plano da armação.

O histórico fica salvo apenas no navegador do aparelho (localStorage).

## Próximos passos

- Câmera ao vivo com guia de enquadramento e distância.
- Calibração automática por cartão na testa.
- Validar a precisão com fotos reais contra pupilômetro.
- Histórico com fotos e sincronização entre aparelhos.
- Empacotar como app Android/iOS com Capacitor.
