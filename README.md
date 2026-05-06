# Maranata

Site do **Ministério Jovem da Igreja Presbiteriana Renovada de Irerê**.

> Maranata (Aramaico): "O Senhor vem!"

## Estrutura

```
maranata/
├── index.html                       # Página única com 4 seções
├── assets/
│   ├── css/style.css                # Estilos (variáveis CSS, sem framework)
│   ├── js/main.js                   # AOS, navegação ativa, ano do footer
│   └── img/
│       └── photos/                  # maranata-01.jpg … maranata-10.jpg
└── README.md
```

## Identidade visual

| Cor | Hex | Uso |
|---|---|---|
| Fundo | `#0a0118` | Body |
| Roxo | `#a855f7` | Acentos, gradient |
| Rosa | `#ec4899` | Gradient |
| Amarelo neon | `#fbbf24` | CTA primária, badges |

**Fontes:** Plus Jakarta Sans (display) + Inter (body) — Google Fonts.

## Seções

1. **Hero** — Carrossel de fundo com cross-fade automático entre as 10 fotos (40s/ciclo) + overlay roxo + título em gradient + CTAs
2. **Encontros** — 3 cards de programação (sexta destacada)
3. **Destaque** — Banner com versículo sobre `maranata-05.jpg`
4. **Contato** — Card centralizado com Instagram + WhatsApp

## Trocar fotos

**Carrossel do hero** — As 10 fotos são referenciadas em `assets/css/style.css` na regra `.hero-slide:nth-child(N)`. Para trocar a ordem ou substituir, edite as URLs.

**Banner de destaque** — Edite `background-image` em `.destaque-banner` no CSS.

Os tempos do carrossel (40s de ciclo, ~4s por foto, fade de ~1s) ficam no `@keyframes hero-cycle` e nos `animation-delay`.

## Como rodar localmente

Abra `index.html` no navegador, ou use XAMPP:

```
http://localhost/maranata
```

## TODOs

- [ ] Confirmar horários reais dos encontros
- [ ] Adicionar logo personalizado (atualmente usa apenas a letra "M" estilizada — também serve como favicon SVG em `assets/img/favicon.svg`)
