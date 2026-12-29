# OpenMoHAA Steam Deck

**[English](README.md)** · Português (Brasil)

**Medal of Honor: Allied Assault** no Steam Deck, com o motor livre
[OpenMoHAA](https://github.com/openmoh/openmohaa), feito para os controles do Deck: mira por
giroscópio, o trackpad direito como mouse, os botões traseiros e vibração. Ele vem com um
launcher próprio, que instala o jogo direto do instalador da GOG e o adiciona à Steam, com a
arte do jogo, para jogar pelo Modo de Jogo.

![Tela inicial do launcher](docs/screenshots/pt-home.jpg)

> Os arquivos do jogo **não** estão incluídos. Você precisa ter a sua cópia original
> (por exemplo, [Medal of Honor: Allied Assault War Chest na GOG](https://www.gog.com/en/game/medal_of_honor_allied_assault_war_chest)).

Esta é a edição para Steam Deck do [OpenMoHAA Android](https://github.com/cricastrocoli/openmohaa-android):
o mesmo launcher e as mesmas mudanças no jogo, para o Deck. Este repositório tem só os
downloads; o código-fonte está no OpenMoHAA Android (a pasta `desktop`), e cada versão indica
exatamente de qual código ela foi feita.

## Destaques

- **Allied Assault, Spearhead e Breakthrough**, os três a partir do instalador do War Chest.
- **Instala pelo instalador da GOG** no próprio Deck, sem precisar de outro computador.
- **Adicionar à Steam** em um passo, com o nome e a arte do jogo: depois ele abre pelo Modo de
  Jogo como qualquer outro jogo. Também cria atalho na área de trabalho do Modo Desktop.
- **Mira por giroscópio**: gire ou incline o Deck para mirar, junto com os analógicos. Sempre
  ligada, só com o dedo no trackpad direito ou só enquanto um botão é segurado (o L2, por
  exemplo, para mirar pela alça).
- **Trackpad direito como mouse**, no estilo trackball (um peteleco continua girando) ou
  clássico.
- **Botões traseiros** (L4, R4, L5, R5): qualquer ação pode ir neles, inclusive salvamento e
  carregamento rápido. Todos os botões podem ser trocados.
- **Vibração** quando você atira, leva um tiro ou algo explode perto.
- **Mira assistida** no modo campanha com controle (opcional), inclinar segurando ou tocando, e a recarga da
  Garand com o pente pela metade.
- Até **90 fps** no modelo OLED, predefinições de gráficos, modelos detalhados a uma distância maior, brilho escolhido numa cena dos seus
  saves, 4:3 ou widescreen.
- **Menu de ajustes dentro do jogo**: pause e aperte Y para mudar a taxa de quadros, a mira,
  o giroscópio, o trackpad, a vibração e mais, sem sair da missão.
- **Menus do jogo pelo direcional**: de botão em botão, pelas listas e pelas barras
  deslizantes. Os analógicos e o trackpad continuam movendo o ponteiro.
- **Na dock ou no Modo Desktop**: mouse e teclado (com velocidade própria do mouse) e monitor
  externo na resolução e frequência totais, mesmo com escala de tela.
- **Saves** passam entre o Deck, o Android e um PC (importar e exportar na página Arquivos do
  jogo).
- **Mods e traduções** (.pk3 ou .zip) ligados e desligados no launcher.
- Português e inglês.

## Capturas de tela

| | |
|---|---|
| ![Praia de Omaha](docs/screenshots/game-1.jpg) | ![Desembarque na praia de Omaha](docs/screenshots/game-2.jpg) |
| ![Base de submarinos](docs/screenshots/game-3.jpg) | ![Rifle de precisão na neve](docs/screenshots/game-4.jpg) |
| ![Uma cidade do norte da África à noite](docs/screenshots/game-5.jpg) | ![Metralhadora fixa MG42](docs/screenshots/game-6.jpg) |

Capturadas num Steam Deck (LCD), no Modo de Jogo. O launcher:

| | |
|---|---|
| ![Giroscópio e trackpad](docs/screenshots/pt-controls.jpg) | ![Botões traseiros](docs/screenshots/pt-buttons.jpg) |
| ![Configurações](docs/screenshots/pt-settings.jpg) | ![Arquivos do jogo](docs/screenshots/pt-files.jpg) |

## Instalação

1. No **Modo Desktop**, baixe o `OpenMoHAA-….-x86_64.AppImage` da
   [versão mais recente](../../releases/latest). Deixe num lugar fixo, como `~/Applications`.
2. Torne o arquivo executável: botão direito nele → **Propriedades** → **Permissões** → marque
   **É executável** (ou rode `chmod +x` nele).
3. Na sua conta da GOG, baixe o instalador de **Windows** do *Medal of Honor: Allied Assault
   War Chest*: o `setup_medal_of_honor_….exe` e os arquivos `….bin`, todos em `Downloads`.
4. Abra o AppImage. Em **Arquivos do jogo**, escolha **Instalar de setup_medal_of_honor_….exe**
   (o launcher encontra o instalador em `Downloads`) e espere a barra encher.
5. Em **Configurações**, escolha **Adicionar à Steam**. A Steam fecha por um instante e abre
   de novo.
6. De volta ao **Modo de Jogo**, o OpenMoHAA está na sua biblioteca, em **Não Steam**.

Se você já tem o jogo instalado num PC, também pode copiar a pasta dele para o Deck: a página
Arquivos do jogo copia o jogo a partir dela.

As **atualizações** chegam sozinhas: uma vez por dia o launcher consulta no GitHub a versão
mais recente (nada sobre você ou o Deck é enviado) e, quando há uma nova, a tela inicial a
oferece, com as novidades. **Atualizar** baixa a nova versão, coloca no lugar do AppImage
antigo (mesmo nome e lugar, então os atalhos da Steam e da área de trabalho continuam
funcionando) e reinicia. Arquivos do jogo, saves e configurações continuam.

À mão é igual: troque o AppImage pelo novo. Se você moveu ou renomeou o arquivo,
**Configurações → Corrigir o atalho da Steam** aponta a Steam para o lugar novo.

## Requisitos

- Steam Deck, LCD ou OLED, com SteamOS.
- A sua cópia do jogo (o instalador do War Chest da GOG, ou a pasta de um jogo instalado).

Outros PCs com Linux x86_64 podem funcionar, mas só o Steam Deck foi testado.

## Créditos

Port para Steam Deck por **cricastrocoli**, desenvolvido com a ajuda de IA generativa:
**Claude** (Anthropic) no desenvolvimento, **DeepSeek** na revisão do plano e do código.

Este projeto só existe graças a:

- **[OpenMoHAA](https://github.com/openmoh/openmohaa)**, da equipe do OpenMoHAA: o motor livre
  que recria o Medal of Honor: Allied Assault.
- **[emileb](https://github.com/emileb/openmohaa)**: as mudanças do OpenMoHAA para Android, base
  deste port.
- **id Software** e **[ioquake3](https://ioquake3.org/)**: o motor do Quake III Arena, base do
  OpenMoHAA.
- **[SDL](https://www.libsdl.org/)** e **[OpenAL Soft](https://openal-soft.org/)**: vídeo,
  controles e áudio.
- **[innoextract](https://constexpr.org/innoextract/)**, de Daniel Scharrer: a importação do
  instalador da GOG.

Detalhes e licenças no
[THIRD_PARTY_NOTICES.md](https://github.com/cricastrocoli/openmohaa-android/blob/main/THIRD_PARTY_NOTICES.md)
do código-fonte.

📺 O projeto no YouTube: [youtube.com/@cricas](https://www.youtube.com/@cricas)

## Licença

GNU General Public License, versão 2, como o OpenMoHAA. O código-fonte está no
[OpenMoHAA Android](https://github.com/cricastrocoli/openmohaa-android).

*Medal of Honor* é marca registrada da Electronic Arts Inc. Este projeto não é afiliado nem
endossado pela Electronic Arts e não inclui nenhum arquivo do jogo. *Steam* e *Steam Deck* são
marcas da Valve Corporation; este projeto não é afiliado à Valve.
