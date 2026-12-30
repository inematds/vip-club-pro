# Visão 2027: você vai dormir ou vai testar?

[![Banner Visão 2027](guia/assets/banner.jpg)](https://inematds.github.io/vip-club-pro/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

> 🪜 **A escada completa, do AL1 ao AL7, com exemplos e quando subir de nível:** [Níveis de autonomia da IA](https://www.inema.club/ia/niveis-de-autonomia-da-ia/), no INEMA.CLUB. É a definição atual da escada; se algum nível estiver descrito de outro jeito aqui, vale a de lá.

A carta de Nei Maldaner para 2027: o centro passa a ser o [INEMA.PRO](https://inema.pro), o INEMA.VIP do Telegram continua atualizado, e o convite é testar. A página traz a carta inteira, o número de dezembro (40,7 bilhões de tokens) e a escada de autonomia AL1 a AL7.

## 📖 Guia de uso

**https://inematds.github.io/vip-club-pro/guia/**

## Quanto custa

Ler a página e o que está no [INEMA.CLUB](https://inema.club) é grátis. O PRO e as imersões presenciais têm condições próprias, que a carta não informa. O pedido pronto roda na IA que você já tiver, dentro do limite do seu plano.

## As três visões

| Visão | Situação |
|---|---|
| Roadmap | o [guia](https://inematds.github.io/vip-club-pro/guia/) |
| Playbook | não há: a página não tem sistema para construir |
| Kit | não há: projeto só de leitura |

## O processo, do início ao fim

1. 🧠 O Nei escreve a carta.
2. 🧠 A sessão monta o corpo em `~/projetos/output/vip-club-pro-guia/corpo.pt.html`, com as imagens e os números do [40bilhoes](https://github.com/inematds/40bilhoes).
3. ⚙️ `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py <repo> --monta` monta a página.
4. 🤖 O mesmo comando com `--idiomas` traduz para EN e ES pelo `inema-traduz`.
5. ⚙️ `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py <repo>` confere o padrão.
6. 🤖 `~/projetos/wifi/scripts/revisor.sh --autor claude` revisa.
7. 🧠 Commit e push; o GitHub Pages publica.
