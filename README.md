# ♟️ Xadrez — 2 Jogadores | Chess — 2 Players

Jogo de xadrez local (humano vs. humano) em **um único arquivo HTML**, sem dependências, sem build step.
Local 2-player chess in **a single HTML file** — no dependencies, no build step.

Projeto do dia — 2026-07-14 · Daily project — 2026-07-14

---

## 🇧🇷 Português

### Como jogar
1. Abra o `index.html` no navegador (duplo clique já basta).
2. Clique numa peça: as casas legais aparecem marcadas com um ponto verde (contorno = captura).
3. Clique na casa de destino para mover. Brancas começam.
4. Use o botão **EN** no canto superior direito para trocar o idioma.

### Funcionalidades
- Tabuleiro 8×8 com regras completas de movimento por peça.
- Turnos alternados, capturas e validação de lances ilegais (peça cravada não se move).
- **Roque** curto e longo, **en passant** e **promoção** de peão (com escolha de peça).
- Detecção de **xeque**, **xeque-mate** e **afogamento** (empate).
- Rei em xeque fica destacado em vermelho.
- Lista de lances, **Desfazer** e **Reiniciar**.
- Interface bilíngue PT/EN com toggle instantâneo.
- Sem IA: apenas humano contra humano, no mesmo dispositivo.

### Como rodar
```bash
git clone https://github.com/Johnferso/daily-project-2026-07-14.git
cd daily-project-2026-07-14
# abra index.html no navegador
```

---

## 🇺🇸 English

### How to play
1. Open `index.html` in your browser (a double click is enough).
2. Click a piece — legal squares show a green dot (green ring = capture).
3. Click the target square to move. White moves first.
4. Hit the **PT** button in the top-right corner to switch languages.

### Features
- 8×8 board with full per-piece movement rules.
- Alternating turns, captures and illegal-move rejection (pinned pieces can't move).
- **Castling** (both sides), **en passant** and pawn **promotion** (with piece picker).
- **Check**, **checkmate** and **stalemate** detection.
- The king in check is highlighted in red.
- Move list, **Undo** and **Reset**.
- Bilingual PT/EN interface with instant toggle.
- No AI: human vs. human, same device.

### How to run
```bash
git clone https://github.com/Johnferso/daily-project-2026-07-14.git
cd daily-project-2026-07-14
# open index.html in your browser
```

---

## 🧪 Testes | Tests
Validado em headless (jsdom) com **39 asserts**, todos verdes: inicialização, toggle PT/EN,
estado inicial (20 lances legais), lances legais/ilegais, en passant, roque, desfazer,
xeque-mate (mate do bobo) e reset.

Validated headless (jsdom) with **39 passing asserts**: init, PT/EN toggle, initial state
(20 legal moves), legal/illegal moves, en passant, castling, undo, fool's-mate checkmate and reset.

## 🛠️ Stack
HTML + CSS + JavaScript puro (vanilla). Estado só em memória — sem `localStorage`.
Vanilla HTML + CSS + JS. In-memory state only — no `localStorage`.

## 📄 Licença | License
MIT — veja / see [LICENSE](LICENSE).
