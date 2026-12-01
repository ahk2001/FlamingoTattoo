# Flamingo Tattoo by Marina Ferrández — Albacete

Sitio web oficial de **Flamingo Tattoo** (Paseo de la Circunvalación, 45 · 02004 Albacete).

## Estrutura do Projeto

```text
Flamingo Tattoo/
├── index.html          # Página principal (Hero, Portfólio, Equipe, Detalhes, Avaliações, FAQ, Contato)
├── styles.css          # Estilos editoriais dark + paleta creme Flamingo Tattoo (#E7D5C7)
├── main.js             # Preloader, scroll morph, lightbox, showcase interativo e triagem WhatsApp
├── studio.json         # Configuração estruturada do estúdio
├── vercel.json         # Headers de segurança e cache estático na Vercel
├── .gitignore          # Exclusão de mídias brutas e arquivos locais
├── .vercelignore       # Exclusão de arquivos não públicos no deploy
└── assets/
    └── images/         # Imagens otimizadas de produção (hero, artistas, estúdio e portfólio)
```

## Segurança e Deploy

- Headers HTTP de segurança configurados em `vercel.json` (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`).
- Cache imutável de 1 ano para `assets/images/`.
- Arquivos brutos locais (`video/`, `assets/videos/`, `assets/ref/`, `info.txt`) e `studio.json` são excluídos do deploy público via `.vercelignore`.
