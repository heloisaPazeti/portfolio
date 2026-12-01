---
title: "Space Invaders"
description: "Um clone do clássico jogo de arcade, desenvolvido do zero em C++ moderno, sem uma engine de jogos."
language: "cpp"
order: 1
cover: "/projects/space-invaders-cpp/cover.png"
tech: ["C++", SDL]
repo: "https://github.com/heloisaPazeti/space-invaders-cpp/"
---

# Space Invaders (C++20 / SDL2)

Um clone do clássico jogo de arcade, desenvolvido do zero em C++ moderno, **sem uma engine de jogos**. SDL2 é utilizada apenas para a janela, a entrada do teclado, a renderização e a saída de áudio. Todo o resto foi implementado manualmente: o loop do jogo, as colisões, a formação de invasores, as barreiras destrutíveis e até mesmo os efeitos sonoros.

Este é um projeto de aprendizado, desenvolvido para praticar C++. É um projeto de fã não oficial, sem qualquer vínculo com a Taito.

![Gameplay](./gameplay.png)

## Funcionalidades

- Loop de jogo com passo de tempo fixo (60 atualizações por segundo), garantindo que a lógica seja determinística
- Formação de invasores de 5x11 que avança em etapas e acelera conforme os invasores são eliminados
- Barreiras destrutíveis: o dano é rastreado pixel por pixel
- OVNI bônus que vale uma quantidade aleatória de pontos
- Vidas, pontuação e ondas que ficam mais rápidas e começam em posições mais baixas
- Efeitos sonoros sintetizados em código (ondas quadradas e ruído), sem arquivos de áudio
- Fonte bitmap integrada para a interface do jogo, sem necessidade de biblioteca de fontes
- Funciona silenciosamente se nenhum dispositivo de áudio estiver disponível

## Controles

| Tecla | Ação |
|------------|-----------------------------------------|
| Left / A   | Mover para a esquerda |
| Right / D  | Mover para a direita |
| Space      | Atirar |
| Enter      | Iniciar a próxima onda / reiniciar após o fim do jogo |
| M          | Ativar / desativar o som |
| Esc        | Sair |

## Compilação

Requisitos: compilador C++20, CMake 3.16 ou superior, SDL2 e SDL2_image.

```bash
# Arch Linux
sudo pacman -S base-devel cmake sdl2 sdl2_image

# Debian / Ubuntu
sudo apt install build-essential cmake libsdl2-dev libsdl2-image-dev

# Fedora
sudo dnf install gcc-c++ cmake SDL2-devel SDL2_image-devel

# macOS (Homebrew)
brew install cmake sdl2 sdl2_image
```

```bash
cmake -S . -B build
cmake --build build
./build/space_invaders
```

A compilação padrão é otimizada. Para uma compilação de depuração, adicione `-DCMAKE_BUILD_TYPE=Debug` ao primeiro comando.

No Windows, instale as bibliotecas com [vcpkg](https://vcpkg.io) (`vcpkg install sdl2 sdl2-image`) e configure com `-DCMAKE_TOOLCHAIN_FILE=<vcpkg root>/scripts/buildsystems/vcpkg.cmake`.

Desenvolvido e testado no Arch Linux. As outras plataformas devem funcionar, mas não foram testadas. O jogo localiza seus recursos em relação ao executável, portanto, pode ser iniciado a partir de qualquer diretório.

## Estrutura do projeto

```
include/   Cabeçalhos
src/       Implementações
assets/    Folhas de sprites e créditos
docs/      Mídia do README
```

| Parte | Responsabilidade |
|-----------------|-----------------------------------------------------------------------|
| `Game` | Loop principal, máquina de estados do jogo, gerencia todos os objetos do jogo |
| `Renderer` | Janela e renderizador SDL (RAII); único código responsável por desenhar |
| `Texture` | Wrapper RAII para uma imagem na GPU |
| `Input` | Estado do teclado: teclas pressionadas e teclas recém-pressionadas |
| `Player` | O canhão: movimento e proteção após ser atingido |
| `InvaderGrid` | Toda a formação: movimentação em etapas, aceleração e quais invasores podem atirar |
| `Invader` | Um invasor: posição, hitbox e pontuação |
| `Bullet` | Um projétil, utilizado por ambos os lados |
| `Ufo` | A nave bônus |
| `Barrier` | Escudo destrutível, um pixel de cada vez |
| `Explosion` | Efeito visual breve |
| `Text` | Fonte bitmap de 3x5 pixels |
| `Synth` | Gera efeitos sonoros como amostras brutas (sem SDL) |
| `Mixer` | Combina vários sons em um único fluxo (sem SDL) |
| `Audio` | Abre o dispositivo de áudio e reproduz os sons |
| `Config` | Todas as constantes ajustáveis (velocidades, tamanhos, pontuação...) |
| `Sprites` | Coordenadas de cada sprite dentro das folhas de sprites |

## Notas técnicas

- **Passo de tempo fixo.** `Game::run` acumula o tempo real decorrido e avança a lógica em etapas idênticas de 1/60 s, enquanto desenha com a frequência permitida pela tela.
- **RAII em todo o código.** Os recursos SDL (janela, renderizador, texturas, superfícies, dispositivo de áudio e bloqueio) são gerenciados por objetos que os liberam em seus destrutores. Não há uso manual de `new` ou `delete`.
- **Movimento da formação.** Os invasores se movem juntos em pequenos saltos; o intervalo entre os saltos diminui conforme os invasores são eliminados, como no arcade original.
- **Barreiras em nível de pixel.** Cada barreira é uma cópia dos pixels do sprite intacto. Um projétil apaga um círculo irregular de pixels no ponto em que atinge a barreira.
- **Áudio procedural.** Os efeitos são gerados a partir de ondas quadradas e ruído, mixados em tempo real no callback de áudio do SDL, com um bloqueio protegendo o mixer compartilhado.

## Créditos e licenças

- **Código:** licença MIT, consulte [`LICENSE`](LICENSE).
- **Arte:** *Invaders From Outerspace - Full Project Asset Pack*, de [Comp-3 Interactive](https://comp3interactive.itch.io/invaders-from-outerspace-full-project-asset-pack). A arte **não** está coberta pela licença MIT. Consulte [`assets/CREDITS.md`](assets/CREDITS.md).
- **Som:** gerado pelo próprio jogo, sem arquivos de áudio.
- **Bibliotecas:** SDL2 e SDL2_image (licença zlib).
- *Space Invaders* é uma marca registrada da Taito Corporation.
