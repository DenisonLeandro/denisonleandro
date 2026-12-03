# Trocar a foto do Dr. Denison Leandro em todos os lugares

A foto nova (1086x1448, retrato vertical) passa a ser a única foto do Dr. Denison no site.

## Onde muda
1. Cards da equipe na página inicial.
2. Card em /profissionais.
3. Página de perfil /equipe/denison-henrique-leandro (foto e dados para o Google).
4. Caixa do autor nos artigos e na página de Direito da Saúde.
5. Imagem de compartilhamento do perfil (WhatsApp, LinkedIn, Facebook).

## Como a foto será preparada
- Versão para os cards: mesmo formato e enquadramento das fotos dos outros advogados.
- Versão quadrada centrada no rosto para perfil e caixa do autor (WebP leve).
- Versão quadrada 600x600 em JPG para compartilhamento, sem ampliar.
- Texto alternativo: "Foto de Dr. Denison Leandro".

## O que não muda
Fotos dos outros advogados, textos e datas dos artigos.

## Conferência
Ver na prévia a página inicial, /profissionais, o perfil e um artigo; conferir og:image 600x600 no perfil.

## Detalhes técnicos
- Recortes com PIL a partir de /mnt/user-uploads/.../WhatsApp_Image_2026-08-05_at_14.05.58.jpeg, enviados com lovable-assets para novos pointers (denison-nova-card.*, denison-nova-rosto.webp, denison-nova-600.jpg); proporção do card copiada de denison.png atual.
- Trocar imports em Team.tsx, profissionais.tsx, authors.ts, equipe.denison-henrique-leandro.tsx (photo + shareImage).
- Pointers antigos não são apagados (podem estar em versões publicadas anteriores).
