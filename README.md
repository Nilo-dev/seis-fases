<div align="center">

<img src="docs/assets/hero.svg" alt="Seis Fases, quiz diário de games e filmes. Seis fases, seis mil pontos." width="100%">

**[▸ Jogar agora](https://seisfases.com.br/)** · [Arquitetura](ARCHITECTURE.md) · [English version](README.en.md)

</div>

> Este repositório é a **vitrine** do jogo: apresentação, capturas e decisões técnicas. **O código-fonte é privado.**

## O que é

Seis Fases é um quiz de games e filmes que roda no navegador, em português e inglês. Cada partida tem seis fases, com até mil pontos em cada uma, num total de seis mil. Sem cadastro e sem limite de partidas.

Foi inspirado nos jogos diários, como Framed e Wordle, mas com um jeito de jogar que não limita você a uma partida por dia: tem o desafio do dia, igual para todo mundo, e a partida livre, para jogar até cansar ou até bater o ranking.

**Para quem é.** Para qualquer pessoa. Não precisa ser jogador nem cinéfilo, e por isso o jogo tem dois temas: Games, para quem viveu a lan house, e Filmes, para a família toda. Se você curte um jogo mais denso, tenho também o [Vanguarda Fria: Azura](https://github.com/Nilo-dev/vanguarda-fria-azura).

## Como se joga

São três tipos de fase, duas vezes cada:

| Fase | O que você faz | Pontos |
|---|---|---|
| **Mais ou menos** (2×) | Escolhe qual dos dois títulos tem a nota maior. | 0 ou 1.000 |
| **Ordenar** (2×) | Arrasta os títulos do mais antigo ao mais novo. | até 1.000 |
| **Chute de ano** (2×) | Chuta o ano de lançamento. Quanto mais perto, mais pontos. | até 1.000 |

- **Desafio de hoje:** as mesmas seis fases para todo mundo, com um novo desafio por dia e sequência de dias seguidos.
- **Partida livre:** fases aleatórias, quantas partidas quiser.
- **Ranking e desafios entre amigos:** ranking por tema, cartão visual para compartilhar o resultado e links para desafiar quem você quiser.

## Em ação

Uma partida do desafio do dia, em quatro momentos.

| Mais ou menos | Ordenar | Chute de ano | Resultado |
|---|---|---|---|
| <img src="docs/media/mais-ou-menos.gif" alt="Escolher qual título tem a nota maior e ver o resultado" width="150"> | <img src="docs/media/ordenar.gif" alt="Arrastar os títulos até a ordem de lançamento" width="150"> | <img src="docs/media/chute-de-ano.gif" alt="Ajustar o ano no controle e confirmar o chute" width="150"> | <img src="docs/media/resultado.gif" alt="Tela de resultado com pontuação final e confete" width="150"> |

## Capturas

![Página inicial no computador: título, resumo e escolha de tema](docs/screenshots/01-home-desktop.jpg)

| Mais ou menos | Ordenar |
|---|---|
| ![Fase 1: qual dos dois jogos tem a nota maior entre os críticos](docs/screenshots/02-fase-mais-ou-menos.jpg) | ![Fase 2: ordenar quatro jogos do mais antigo ao mais novo](docs/screenshots/03-fase-ordenar.jpg) |

| Chute de ano | No celular |
|---|---|
| ![Fase 3: chutar o ano de lançamento com o controle de ano](docs/screenshots/04-fase-chute-de-ano.jpg) | <img src="docs/screenshots/05-home-mobile.jpg" alt="Página inicial no celular" width="260"> |

## Tecnologia

`Ruby (Rack)` · `Puma` · `MariaDB` · `Docker Compose` · `nginx` · `PWA` · `PT/EN`

O backend é **Ruby puro sobre Rack, sem Rails nem outro framework**. O front é HTML e JavaScript sem framework, instalável como PWA.

## Decisões que valem destacar

- **Pontuação calculada no servidor.** O navegador só envia as respostas. Assim, ninguém turbina o resultado mexendo no código do cliente.
- **Catálogo próprio e curado.** Em vez de depender de APIs externas, o jogo usa uma base só com os títulos, notas e anos que interessam, guardada no banco e versionada. Um painel privado de curadoria permite revisar, publicar e desfazer, e avisa sobre duplicatas e títulos homônimos.
- **Desafio diário testável.** O sorteio usa uma semente do dia e o relógio é injetável, então o mesmo desafio sai igual para todos e os testes controlam o tempo.
- **TDD desde o início.** Mais de 250 testes em Ruby e JavaScript, mais um fluxo ponta a ponta no navegador. Cada regra de pontuação nasceu com teste.
- **Segurança e privacidade como parte do produto.** Política de segurança de conteúdo estrita, sem scripts inline, checagem de origem nas gravações e limite de requisições. Política de privacidade, termos de uso e apagamento de dados, em conformidade com a LGPD.
- **Conteúdo visível sem JavaScript.** As páginas chegam com o texto já no HTML, com `canonical`, `hreflang` PT/EN, Open Graph e dados estruturados, o que ajuda buscadores e leitores de tela.
- **Operação simples.** Tudo em contêineres com Docker Compose, backup diário do catálogo e documentação de operação.

Mais detalhes em [ARCHITECTURE.md](ARCHITECTURE.md).

## Como eu faço

Programo com IA todos os dias (Claude Code). Eu defino o que o jogo é, as regras e a arquitetura, reviso cada mudança e aprovo o que vai ao ar, com testes automatizados no caminho. A IA acelera a escrita; as decisões e a responsabilidade são minhas.

## Próximos passos

Sem datas, só a direção:

- Novos temas além de Games e Filmes.
- Melhorar a experiência em dispositivos móveis.

## Status e código

O jogo está **no ar**. Feedback é muito bem-vindo, de bugs a sugestões (pelo link "Reportar bug" no rodapé do jogo).

O código é privado e todos os direitos sobre o jogo e este material são reservados. As notas e os anos são aproximados, só para diversão. Marcas e títulos citados pertencem aos seus donos.

---

Feito por [Danilo Machado de Souza](https://github.com/Nilo-dev) · [LinkedIn](https://www.linkedin.com/in/danilo-machado-de-souza) · Parte da [Morph Systems](https://morphsys.com.br/)
