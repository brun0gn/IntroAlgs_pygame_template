# Corrida dos PUCAmigos

Projeto final da disciplina de Introdução a Algoritmos/Programação, desenvolvido com Python e Pygame.

**Tema:** Inteligência Artificial no Cotidiano: Aplicações e Uso Responsável.
**Recorte do grupo:** mobilidade inteligente, com carros autônomos e assistentes de rota.

> **Status: versão final (Entrega 3).**

## Integrantes do grupo

- Joaquim de Assis Santana
- Bruno Gonçalves Belo
- Heitor Leonardo Leal
- Rafael Andrade Claudino

## Descrição do jogo

Corrida 2D com visão de cima, em **tela dividida**: à esquerda fica a pista do jogador, à direita a pista do **carro autônomo (IA)**. As duas pistas têm exatamente os mesmos obstáculos e baterias. A partida tem 3 rounds, e a cada round a pista fica mais difícil.

O tema de IA aparece nas regras, e não só no cenário:

- **O rival é um carro autônomo com sensor imperfeito.** Ele detecta obstáculos dentro de um alcance e desvia sozinho, mas às vezes o sensor falha e ele bate. No painel dele, caixas **verdes** mostram o que foi detectado e caixas **vermelhas** mostram o que o sensor não viu.
- **O jogador tem um assistente de rota (IA).** Ele destaca em verde a faixa que sugere para a próxima fileira de obstáculos, mas pode errar (e a confiança dele cai a cada round). Quem segue a sugestão sem olhar a pista se dá mal. É a lição de **confiabilidade e análise crítica**: a IA ajuda, mas a decisão final é de quem dirige.
- **Baterias** (energia limpa) dão impulso de velocidade. Cones, poças de óleo, buracos e nuvens de poluição fazem o carro perder velocidade. A IA rival ignora as baterias.

## Objetivo do jogador

Vencer o carro autônomo em **2 dos 3 rounds**, cruzando a linha de chegada antes dele.

## Regras do jogo

- Cada round é uma corrida de 700 m. Vence o round quem cruzar a linha de chegada primeiro.
- Bater em um obstáculo reduz a velocidade na hora e limita a velocidade máxima por alguns segundos.
- Pegar uma bateria dá velocidade extra por 2,5 segundos.
- A cada round a IA fica mais rápida e o sensor dela mais preciso, mas a pista fica mais cheia e o assistente de rota menos confiável.
- Cada round vencido vale 1 ponto. Quem chegar a 2 pontos vence a partida.
- A partida termina em vitória ou derrota, com opção de jogar de novo.
- Ao fim de cada round aparecem o resultado, as estatísticas (baterias, batidas, erros do assistente) e uma dica de uso responsável de IA.
- O **melhor tempo** de um round vencido é gravado em `data/recorde.txt`.

## Controles

- Seta esquerda / **A**: mover para a esquerda
- Seta direita / **D**: mover para a direita
- Seta para cima / **W**: acelerar
- Seta para baixo / **S**: frear
- **Enter**: começar a partida, avançar para o próximo round e jogar de novo
- **Esc**: sair do jogo

## Como executar o projeto

```bash
git clone https://github.com/brun0gn/IntroAlgs_pygame_template.git
cd IntroAlgs_pygame_template
pip install -r requirements.txt
python main.py
```

> **Sobre o `pygame-ce`:** o `requirements.txt` usa o `pygame-ce` (Community Edition) no lugar do `pygame`, porque o `pygame` comum não tem versão pronta para Python 3.14 e a instalação falha ao compilar. O `pygame-ce` é compatível e o código continua com `import pygame`. Não instale os dois ao mesmo tempo no mesmo ambiente.

## Como executar os testes

```bash
python -m pytest
```

## Integração temática: onde verificar

| Aspecto do uso responsável de IA | O que se vê no jogo | Onde está no código |
|---|---|---|
| Confiabilidade | O assistente de rota às vezes sugere uma faixa com obstáculo | `sugerir_faixa()` em `src/funcoes.py` e `atualizar_assistente()` em `src/partida.py` |
| Limites e falhas de sensores | O carro autônomo não detecta algumas fileiras e bate | `percebeu_obstaculo()` em `src/funcoes.py` e `mover_ia()` em `src/partida.py` |
| Transparência | A tela mostra a confiança do assistente, a precisão do sensor e as caixas verdes/vermelhas | `desenhar_titulo_painel()` e `desenhar_painel()` em `src/desenho.py` |
| Análise crítica | Ao fim do round aparece quantas sugestões estavam erradas e uma dica | `mensagem_assistente()` em `src/partida.py` e `DICAS_IA` em `src/config.py` |
| Mobilidade sustentável | Baterias dão impulso; poluição e óleo atrapalham | `TIPOS_OBJETO` em `src/config.py` |

A "IA" do jogo é **simulada** com regras e sorteios (probabilidades por round, em `RODADAS`). Não há aprendizado de máquina.

## Estrutura do projeto

- `main.py`: ponto de entrada da aplicação.
- `src/`: código-fonte principal do jogo.
  - `jogo.py`: loop principal (eventos, atualização e desenho) e leitura do teclado.
  - `partida.py`: estado da partida, rounds, colisões, IA rival e assistente de rota (sem desenho).
  - `funcoes.py`: funções de lógica pequenas e testáveis (física, geração da pista, decisões da IA, regras).
  - `desenho.py`: tudo o que aparece na tela (pistas, HUD, menu e resultados).
  - `sprites.py`: sprites desenhados por código (carros, cone, óleo, buraco, poluição, bateria).
  - `dados.py`: leitura e gravação do recorde em arquivo.
  - `config.py`: constantes (tela, física, rodadas e caminhos).
- `assets/`: imagens, fontes e sons (o jogo usa só formas desenhadas por código).
- `data/`: arquivos persistentes (recorde).
- `tests/`: testes unitários com `pytest`.
- `docs/`: documentação do projeto, incluindo a proposta (`docs/proposta.md`).

## Funcionalidades

- Janela do Pygame, loop principal e tela inicial com regras.
- Corrida completa em tela dividida, com aceleração, freio e movimento lateral.
- Quatro tipos de obstáculo, baterias, penalidade de velocidade e impulso.
- Carro autônomo rival com sensor que pode falhar e assistente de rota que pode errar.
- Placar de rounds, cronômetro, barra de progresso, velocidade e diferença entre os carros.
- Vitória, derrota e opção de jogar de novo; recorde de melhor tempo salvo em arquivo.
- Testes automatizados para a lógica (`pytest`).

## Melhorias futuras (não implementadas)

- Sons (motor, batida, vitória) e música.
- Escolha de dificuldade no menu.
- Pistas diferentes em cada round, com cenários e animações.

## Decisões técnicas

- O código usa **funções e dicionários** (sem classes), como visto na disciplina. A lógica da partida fica separada do desenho, o que permite testar as regras sem abrir janela.
- O movimento usa o tempo de cada quadro (`dt`), então a velocidade do jogo não depende do FPS.
- O "mundo" é uma pista vertical: cada carro tem uma distância percorrida, e a tela mostra os objetos em relação a ela.
- Pista, rival e assistente usam sorteio (`random`). Os testes passam sementes fixas para ter resultados repetíveis.
- Os sprites são formas simples desenhadas por código, conforme o escopo da proposta.

## Recursos externos utilizados

- **Template da disciplina** (`IntroAlgs_pygame_template`): estrutura de pastas, função `pegar_sprite()` e `assets/imagens/spritesheet.bmp` (os dois últimos não são usados no jogo final).
- **Bibliotecas:** [Python](https://www.python.org), [pygame-ce](https://pyga.me) e [pytest](https://docs.pytest.org).
- **Fonte:** fonte padrão do Pygame.
- **Imagens e sons:** carros, obstáculos e itens são desenhados por código; nenhuma imagem, fonte ou som foi baixado da internet.
- **Assistente de IA:** o Claude (Anthropic), pelo Claude Code, foi usado para gerar o código do jogo, os testes e a documentação, a partir da proposta e dos pedidos do grupo. O grupo é responsável por revisar, testar e saber explicar o projeto.
