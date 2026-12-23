<p align="center">
  <img src="images/logo.png" alt="Infinite Spell" width="600">
</p>

<p align="center">
  Existe uma magia que a Academia Arcana apagou dos registros. Elio vai encontrá-la.
</p>

<p align="center">
  <a href="https://luanws.github.io/infinite-spell/"><strong>Jogar a demo no navegador</strong></a>
</p>

<p align="center">
  <img src="images/gameplay.gif" alt="Três fases sendo resolvidas: luz e espelhos, sombras e blocos do céu" width="640">
</p>

> Este repositório é uma vitrine do projeto. O código-fonte é privado e o jogo está em desenvolvimento.

## O jogo

Nos corredores da Academia Arcana, sussurra-se sobre uma magia proibida. Os grimórios estão trancados, os guardas não dormem, e Elio decide descobrir por que a academia esconde esse segredo com tanto cuidado.

Infinite Spell é um puzzle em labirintos. O mago não anda casa por casa: ele desliza até bater num obstáculo, então cada parada é uma decisão. O objetivo é chegar ao livro, e cada ala da academia traz uma regra nova que se combina com as anteriores.

Além da campanha, há chefes, modo roguelike com fases geradas, cooperativo para dois magos e um editor de fases com publicação para a comunidade. Dá para jogar com teclado, controle ou toque.

## As alas da academia

| | |
| --- | --- |
| ![Galeria dos espelhos](images/galeria-dos-espelhos.webp) **Galeria dos espelhos:** desvie feixes de luz para abrir as portas. | ![Vale das sombras](images/vale-das-sombras.webp) **Vale das sombras:** sombras deslizam junto com o mago. |
| ![Observatório](images/observatorio.webp) **Observatório:** o céu troca a cada movimento, e os blocos do sol e da lua abrem e fecham. | ![Sala do rei](images/sala-do-rei.webp) **Sala do rei:** use o movimento das peças de xadrez contra os inimigos. |
| ![Torre do relógio](images/torre-do-relogio.webp) **Torre do relógio:** o tempo avança para a direita e volta para a esquerda. | ![Forja magnética](images/forja-magnetica.webp) **Forja magnética:** ímãs puxam blocos até o mago. |
| ![Pico Gelado](images/pico-gelado.webp) **Pico Gelado:** blocos de gelo também deslizam até bater. | ![Biblioteca](images/biblioteca.webp) **Biblioteca:** catracas de escada e tinteiros que derramam tinta. |

A campanha começa no Tutorial e no [Átrio](images/atrio.webp), um jardim com plantas carnívoras. E existe mais uma ala: **???**

## Por dentro do projeto

- **Solver nativo em C++:** uma extensão do Godot simula as regras do jogo e resolve as fases por busca em largura. Ela é usada no gerador, nas dicas, no editor e na inteligência dos chefes, e roda em Windows, Android e na web.
- **Gerador de fases:** sorteia candidatas em várias threads, usa o solver para medir a solução e remove o que não faz falta ao quebra-cabeça. É o que alimenta o modo roguelike.
- **Editor de fases:** o jogador monta, testa, publica e avalia fases dentro do próprio jogo.
- **Cooperativo em rede:** WebSocket na rede local e WebRTC entre os dois jogadores no online, com reconexão após quedas.
- **Backend:** Supabase com login anônimo, regras de acesso por linha, fases da comunidade, avaliações e eventos de jogo, com o banco versionado em migrations.
- **Análise de dados:** um relatório em PDF mostra atividade, funil da campanha e dificuldade das fases.
- **Testes automatizados:** mais de 300 testes cobrem solver, fases, entidades, editor e interface.
- **Publicação automática:** o GitHub Actions compila a extensão nativa, roda os testes, publica o site com a versão web e gera as versões para Windows e Android.

## Tecnologias

| Parte | Tecnologias |
| --- | --- |
| Jogo | Godot 4, GDScript, GDExtension em C++ |
| Rede | WebRTC, WebSocket |
| Backend | Supabase, PostgreSQL |
| Site | React, TypeScript, Tailwind CSS, Vite |
| Análise e ferramentas | Python, Matplotlib |
| Testes e publicação | GUT, GitHub Actions, GitHub Pages |

## Créditos

- Design e desenvolvimento: [Luan Willig Silveira](https://github.com/luanws).
- Artes criadas com apoio de ferramentas de geração de imagem por IA e adaptadas para o jogo.
- Fontes [Poppins](https://fonts.google.com/specimen/Poppins) e [Righteous](https://fonts.google.com/specimen/Righteous), sob a SIL Open Font License.
- Feito com [Godot Engine](https://godotengine.org).

As imagens de fases são capturas do jogo em execução. Todos os direitos sobre o jogo, o nome, o logo e as imagens são reservados.
