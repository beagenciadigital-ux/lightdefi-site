# LightDeFi — site institucional (cópia do arquivo)

Cópia fiel do lightdefi.org a partir do snapshot do Wayback Machine
`20251006082944` (06/10/2025), feita em 25/12/2026 porque o site original
estava fora do ar (503). WordPress/Elementor espelhado como estático:
home, /blog/ e /team/ + CSS/JS/imagens/fontes originais.

Ajustes pedidos pelo dono:
- Link de compra (antes PancakeSwap) → https://dex.lightdefi.org
- Menu: White Paper → https://dex.lightdefi.org/whitepaper-light-defi.pdf
- Menu: CertiK Audit → https://dex.lightdefi.org/certik-audit-light-defi.pdf

`mirror.py` reproduz o espelhamento. Deploy: qualquer hospedagem estática
(Cloudflare Pages) apontando a raiz deste repo; domínio lightdefi.org
após aprovação do dono.

## UX/UI (25/12/2026)

- Framework: **Tailwind CSS 3.4 + componentes no padrão shadcn/ui**
  (tokens em `assets/tailwind.src.css`, config em `tailwind.config.js`).
  Build: `npx tailwindcss@3.4.17 -c tailwind.config.js -i assets/tailwind.src.css -o assets/tailwind.css --minify`
- Menu mobile: drawer (shadcn Sheet) escuro, itens inteiros, toque 52px,
  fecha no X, no fundo, no Esc e ao tocar num link.
- Componentes: Button, Card (estatísticas e posts do blog), Progress
  (Redistribution 50/30/20), Input, Alert (formulários), Sheet (menu).
- Fotos da equipe: as 6 (Germano, Jonatas, Ricardo, Leonel, Daniel,
  Anderson) locais em `wp-content/uploads/2021/12/*.jpg.webp`.
- Dados ao vivo: GeckoTerminal + GoPlus, com fallback (supply via RPC BSC,
  demais "—") sem deixar placeholder na tela.
- Compartilhar (25/12/2026): botão Share nas 3 páginas (home, blog, team),
  na barra flutuante inferior — acima do Buy na home, sozinho à direita em
  blog/team. Compartilha a URL e o título da página visitada (Web Share API;
  sem suporte, copia o link com feedback "Link copied!"). OG/Twitter Card e
  canonical por página conferidos.
- Imprensa (25/12/2026): MSN fora; logo Forbes (mobile e desktop) linka
  para a matéria da Forbes ESG de 08/2021 "Criptomoeda é lançada no
  Brasil para estimular geração de energia solar"
  (forbes.com.br/forbes-esg/2021/08/criptomoeda-e-lancada-no-brasil-para-estimular-geracao-de-energia-solar/).
  Slot MSN removido para não duplicar o logo Forbes que já existia.
