# Arquitetura do Seis Fases

[Voltar ao README](README.md) · [English version](ARCHITECTURE.en.md)

Este documento descreve como o jogo é organizado, sem mostrar código (o código-fonte é privado).

<img src="docs/assets/architecture.svg" alt="Diagrama: jogador, borda nginx, aplicação Ruby em Rack sobre Puma e banco MariaDB em sequência, com curadoria, testes, privacidade e operação como apoio." width="100%">

## Ideia central

O navegador é só a interface. **Tudo que decide resultado acontece no servidor**: quais títulos entram na partida, se uma resposta está certa e quantos pontos ela vale. O cliente mostra as fases, coleta as respostas e exibe o que o servidor devolve.

O backend é Ruby puro sobre Rack. Cada responsabilidade é uma peça pequena e testável, em vez de um framework que faz tudo.

## O caminho de uma partida

1. O jogador escolhe o **tema** (Games ou Filmes) e o **modo** (desafio de hoje ou partida livre).
2. O servidor **monta a partida** sorteando seis fases do catálogo: duas de cada tipo. No desafio diário o sorteio usa a semente do dia, então todo mundo recebe as mesmas fases. Na partida livre o sorteio é aleatório.
3. O jogador responde fase a fase. Cada resposta vai ao servidor, que **valida e pontua**.
4. No fim, o servidor devolve o total, atualiza a **sequência de dias** e o **ranking**, e o cliente monta o **cartão de compartilhamento** e o link de desafio entre amigos.

## Peças principais

| Peça | Responsabilidade |
|---|---|
| Web | Rotas, cabeçalhos de segurança, checagem de origem nas gravações e limite de requisições. |
| Serviço de jogo | Orquestra a partida: monta, recebe respostas e fecha o resultado. |
| Montagem de partidas | Escolhe as fases a partir do catálogo, com um sorteador que aceita semente. |
| Pontuação | Regras puras de pontos de cada tipo de fase, incluindo a curva do chute de ano. |
| Catálogo | Títulos, notas e anos. Existe em memória (testes) e em MariaDB (produção) atrás da mesma interface. |
| Apelidos | Moderação dos nomes que aparecem no ranking. |
| Idiomas | Dicionário PT/EN no servidor e no cliente. |
| Métricas e relatos | Contadores de uso e o formulário de reporte de bugs. |
| Curadoria (admin) | Aplicação separada e privada para manter o catálogo. |

## Decisões e por quê

**Rack puro, sem framework.**
O jogo é pequeno e tem poucas rotas. Escolhi controlar cada peça e manter poucas dependências. É o que eu conheço bem e o que mantém a superfície de ataque e o tempo de inicialização baixos.

**Pontuação no servidor.**
É a única forma de o ranking ter valor. O cliente nunca informa pontos, só respostas.

**Relógio e sorteio injetáveis.**
Como o tempo e o sorteio entram como dependências, os testes fixam "hoje" e a semente. Isso torna o desafio diário e a sequência de dias testáveis sem esperar a meia-noite.

**Armazenamento atrás de uma interface.**
O mesmo contrato é implementado em memória e em banco. A suíte de testes roda rápida e sem infraestrutura, e a produção troca só a implementação.

**Catálogo no banco, versionado.**
A base de títulos já viveu em arquivos versionados no Git, mas atualizar o código podia sobrescrever a curadoria. Hoje ela mora no banco, com versões, rascunho e publicação, e scripts de importação e curadoria.

**Curadoria separada do jogo.**
O painel administrativo é uma aplicação à parte, privada. Ele detecta duplicatas e homônimos, pagina, permite desfazer e mantém uma fila de ambiguidades para decidir depois.

**HTML com conteúdo, JavaScript sem framework.**
A home e as páginas legais chegam renderizadas, com `canonical`, `hreflang`, Open Graph e dados estruturados. O JavaScript é dividido em módulos pequenos: partida, ordenação por arrastar, sequência de dias, PWA, idiomas e privacidade.

## Qualidade

- **TDD:** mais de 250 testes em Ruby e JavaScript, cobrindo pontuação, montagem de partidas, API, relógio, sorteio, apelidos, idiomas, páginas e o painel de curadoria.
- **Ponta a ponta:** testes automatizados que exercitam o jogo no navegador.
- **Segurança:** política de segurança de conteúdo estrita (sem script nem estilo inline), checagem de origem, limite de requisições e contêineres com permissões mínimas.
- **Privacidade:** política de privacidade e cookies, termos e apagamento dos dados do jogador, em conformidade com a LGPD.

## Organização do projeto (simplificada)

```text
lib/
  web            rotas e cabeçalhos
  game_service   orquestração da partida
  scoring        regras de pontos
  match_builder  montagem das fases
  catalog        catálogo (memória e MariaDB)
  admin/         curadoria
public/          páginas e módulos JavaScript, service worker, manifesto PWA
test/            suíte de testes (Ruby, JavaScript e ponta a ponta)
```

Os nomes são ilustrativos: mostram a divisão de responsabilidades, não a estrutura exata de pastas.
