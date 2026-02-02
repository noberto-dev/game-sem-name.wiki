Welcome to the game-sem-name wiki!

# Documentação do Projeto

---

## 1 - Visão Geral

**Tecnologia:** Unity + C# + .NET 2.1 Standard

**Resumo do projeto:**
O jogo é um 2D pixel de ação e plataforma, com inspiração em Metroidvania, ambientado em um cenário futurista com elementos de Dark Fantasy e temática de fé. O projeto está sendo desenvolvido na engine Unity, com foco em código modular, organização por estados e boas práticas de Programação Orientada a Objetos.

**Objetivo:**
Criar um jogo funcional e bem estruturado que aplique, na prática, os conceitos ensinados na disciplina de POO, priorizando jogabilidade sólida, arquitetura clara e mecânicas centrais bem implementadas, mesmo que o escopo seja reduzido em relação à ideia inicial.

---

## 2 - Descrição detalhada do projeto

### O que é um Metroidvania?

Metroidvania é uma subcategoria de jogos caracterizada por:

* Mapa interconectado
* Exploração não linear
* Backtracking (retorno a áreas já visitadas)
* Progressão baseada em habilidades
* Visão lateral (sidescrolling)

O projeto se inspira nesses conceitos, mas adapta o escopo para ser viável dentro do tempo e da complexidade do desenvolvimento acadêmico.

---

## 2.1 Funcionalidades do jogo

### Motor do Jogo

* Unity Engine
* Programação em C# com foco em POO
* Uso de State Machines para controle de estados do jogador e inimigos

### Interface Gráfica

* Jogo de plataforma 2D com câmera lateral
* Cenários exploráveis conectados entre si
* Sistema de câmera dinâmica utilizando Cinemachine
* Jogo em tela cheia
* Interface simplificada contendo:

  * Barra de vida do jogador

> ❗ Funcionalidades originalmente planejadas, mas removidas por escopo e organização de tempo:
>
> * Sistema de níveis (level)
> * Sistema de poderes e barra de poderes
> * Exibição de habilidades especiais na HUD

### Mecânicas Implementadas

* Movimentação do jogador
* Pulo e física ajustada
* Dash
* Sistema de estados do jogador
* Sistema de câmera com troca de foco (ex: áreas de puzzle)
* Colisões e interação com o cenário

### Extras

* Efeitos sonoros básicos (ações do jogador e interações principais)

> ❗ Funcionalidades removidas ou não implementadas:
>
> * Salvamento de progresso em JSON
> * Comandos de voz
> * Dublagem real

---

## 3 - Roadmap: Etapas de entrega do projeto (Ajustado)

### Fase 1: Fundamentos de C# e POO (30 dias)

*Período: 5 de maio a 4 de junho*

* Introdução ao C#

  * Sintaxe básica
  * Tipos de dados
  * Estruturas de controle

* Programação Orientada a Objetos

  * Classes e objetos
  * Encapsulamento
  * Herança
  * Polimorfismo
  * Interfaces

---

### Fase 2: Introdução à Unity e Planejamento (40 dias)

*Período: 5 de junho a 14 de julho*

* Instalação e configuração da Unity
* Estrutura de projetos
* GameObjects, Components, Prefabs e Cenas
* Scripting em Unity
* Planejamento inicial do jogo
* Criação do documento de design (GDD simplificado)

---

### Fase 3: Desenvolvimento do Jogo (128 dias)

*Período: 15 de julho a 19 de novembro*

* Prototipagem

  * Movimentação
  * Câmera
  * Estados do jogador

* Desenvolvimento de funcionalidades

  * Mecânicas principais
  * Ajustes de física
  * Criação de cenários
  * Implementação de puzzles

* Testes e ajustes

  * Correção de bugs
  * Ajustes de jogabilidade

> ❗ Etapa removida:
>
> * Implementação de comando de voz

---

### Fase 4: Polimento e Entrega (60 dias)

*Período: 20 de novembro a 31 de janeiro*

* Polimento

  * Ajustes finais de jogabilidade
  * Refinamento da câmera e controles

* Documentação

  * Instruções de execução
  * Explicação da arquitetura do código

* Preparação para apresentação

* Revisão final

* Entrega do projeto

---
