# 🐹 Porquinho Runner

Um jogo arcade em **pixel art** feito com HTML5, CSS3 e JavaScript puro — sem bibliotecas, sem instalação. Basta abrir o arquivo no navegador e jogar!

---

## 🎮 Como Jogar

| Controle | Ação |
|---|---|
| `WASD` ou `← ↑ → ↓` | Mover o porquinho |
| `BARRA DE ESPAÇO` | Pular sobre obstáculos |

### Objetivo
Controle o porquinho-da-índia por uma estrada infinita, coletando alimentos e desviando (ou pulando!) de obstáculos.

---

## 🥕 Itens Coletáveis

| Item | Pontos |
|---|---|
| 🥕 Cenoura | +10 pts |
| 🥒 Pepino | +15 pts |
| 🍓 Morango | +25 pts |

## ☠️ Obstáculos

- 🐱 **Gato faminto** — se mover em sua direção
- 🌿 **Alface** — perigosa! (irônico para um porquinho-da-índia)
- 🚧 **Cerca** — bloqueio fixo na estrada

> Você pode **pular** sobre qualquer obstáculo pressionando `ESPAÇO`!

---

## ⚡ Sistema de Dificuldade

A velocidade da estrada aumenta progressivamente:
- A cada ~5 segundos, um novo nível é adicionado
- Até **12 níveis** de velocidade máxima
- A frequência de obstáculos também aumenta

---

## 🛠️ Tecnologias

- **HTML5 Canvas** para renderização 2D
- **JavaScript puro** (ES6+) — game loop com `requestAnimationFrame`
- **Web Audio API** para efeitos sonoros procedurais
- **CSS3** para o layout e efeitos visuais da página
- Nenhuma biblioteca externa — zero dependências!

---

## 🚀 Como Executar

1. Clone este repositório:
   ```bash
   git clone git@github.com:professortoniati/porquinho-runner.git
   ```
2. Abra o arquivo `porquinho-game.html` diretamente no navegador.

Isso é tudo! Não precisa de servidor, npm, ou qualquer instalação.

---

## 📁 Estrutura

```
porquinho-runner/
├── porquinho-game.html   # Jogo completo (HTML + CSS + JS em um único arquivo)
└── README.md
```

---

## 📸 Screenshot

> Estrada de terra com grama nas laterais, flores e arbustos decorativos, porquinho animado, obstáculos e coletáveis em pixel art.

---

Feito com ❤️ e JavaScript puro.
