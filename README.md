# Guia do Mestrado — FFCLRP-USP 2026–2028 (`A Salinha`)

Guia pessoal de estudos e acompanhamento do mestrado no PPG em Psicobiologia da FFCLRP-USP (Érica Mascarenhas). Aplicação estática em HTML/CSS/JS puro que roda direto no navegador e salva seus dados no `localStorage` do aparelho (com exportação/restauração em JSON).

**Acesse:**
- **A Salinha (principal · v8):** https://elecktralee.github.io/guia-mestrado-ffclrp/
- **Guia Completo (acervo acadêmico detalhado):** https://elecktralee.github.io/guia-mestrado-ffclrp/guia-completo.html

## O que tem dentro (`index.html`)

- **Vila em 9 locais pixel art** com escala proporcional personagem × móveis e paletas/materiais próprios:
  - `Início` (Pátio do campus), `A Salinha` (com bandeja **Decorar** de 10 props interativos), `Biblioteca Gigante` (pedra azul-ardósia, 2 andares e ala de PCs), `Escolinha · Método DeepSeek` (menta pastel e molduras brancas), `Cat Café` (tijolinho pêssego e estufa de ferro grafite), `Cachoeira & Cabana`, `Taberna das Missões` (pedra cinza, terracota e cobre), `Bistrô da Vila` (azulejos azul-cobalto, estuque damasco e terracota hexagonal) e `Mapa`.
- **17 personagens animados** andando por grafos de caminhos (`NAV_GRAPH` + BFS), incluindo `Érica`, `Bia`, `Teo`, `Nina`, `Léo`, `Íris`, `Clara`, `Breno`, `Helena`, `Caio` e os mascotes `Pipoca`, `Mingau`, `Cinza`, `Creme`, `Bolota`, `Tofu` e `Amora`, com **Almanaque** completo.
- **Camarim da Érica (v3):** **16 cortes** de cabelo, **13 cores**, **7 tons de pele** (padrão `Porcelana`), **13 roupas**, **8 acessórios** e **7 companheiros** que passam a seguir a personagem.
- **Escolinha · Método DeepSeek:** cronômetro de sprint (`5 / 10 / 25 min`), Camadas 0–3, Ritual em lote, Protocolo (1–8), Mapa do Campo e Meu Perfil.
- **Radar de Janelas:** 21 oportunidades reais (editais USP, eventos, congressos e bolsas) com filtros, busca, triagem por estrela/status e criação de novos itens.
- **Painel de rotina:** Plano do dia, cronômetro de estudo, hábitos semanais, próximos marcos (CEP aprovado em 10/12/2026), jornada 2026–2028 e backup em JSON.

## Acervo acadêmico preservado (`guia-completo.html`)

A versão clássica detalhada permanece intacta e acessível pelo menu **Mestrado → Guia Completo (Clássico)** e pelo rodapé: `Raio-X`, `Minha Rotina`, `O Ano`, `Calendário`, `Capítulos`, `Biblioteca`, `Revisões (D+1/D+7/D+30)`, `Simulador`, `Baralho Anki`, `Mapa Teórico`, `Instrumentos & CEP`, `Matriz`, `Pipeline de Publicações` e `Editais & Mobilidade`.

## Arquivos

- `index.html` — `A Salinha` v8 (interface principal).
- `guia-completo.html` — versão acadêmica detalhada preservada.
- `assets/cena/` — 11 cenas pixel art PNG (dia e noite).
- `assets/props/` — 10 props interativos PNG da bandeja `Decorar`.
- `assets/sprites/` — 17 spritesheets animados PNG (4 frames).
- `assets/stickers/` — 4 stickers PNG dos mascotes.
- `.nojekyll` — evita processamento Jekyll no GitHub Pages.

## Aviso

Página pessoal de estudo. Datas marcadas como estimadas são previsões e não compromissos oficiais do programa.
