<h1 align="center">VectorCraft</h1>

<p align="center">
  <b>Ilustração vetorial: uma reimplementação clean-room e de código aberto do Adobe Illustrator, refeita em Rust puro.</b>
</p>

<p align="center">
  Uma versão rápida, de código aberto e clean-room do fluxo de trabalho do Adobe Illustrator. Roda nativamente no
  macOS, Windows, Linux e FreeBSD, e no navegador via WebAssembly. Feito pela equipe ArtCraft.
</p>

<p align="center">
  <img alt="Status: em desenvolvimento ativo" src="https://img.shields.io/badge/status-in%20active%20development-e8573f">
  <img alt="Escrito em Rust puro" src="https://img.shields.io/badge/pure-Rust-b83a24?logo=rust&logoColor=white">
  <img alt="Roda no macOS, Windows, Linux, FreeBSD e na web" src="https://img.shields.io/badge/runs%20on-macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20FreeBSD%20%C2%B7%20Web-555555">
  <img alt="Servidor MCP para agentes" src="https://img.shields.io/badge/agents-MCP%20server-555555">
  <img alt="Licença: MIT OU Apache-2.0" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-555555">
</p>

> [!NOTE]
> **Cópia privada** de [storytold/vectorcraft](https://github.com/storytold/vectorcraft), com o README traduzido para o português. O projeto original é mantido pela equipe ArtCraft.

<p align="center">
  <a href="https://getartcraft.com/apps/vectorcraft"><b>VectorCraft no getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Todos os Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/shot-1-neon.png" alt="VectorCraft editando o pôster Neon Drive: o título está selecionado, o painel Aparência mostra as configurações do Brilho Externo ao vivo e o painel Propriedades mostra as configurações de caractere" width="100%">
  <br><sub><b>Neon Drive</b>: um sol recortado com Pathfinder, Brilho Externo ao vivo no texto e na grade, e máscaras de recorte · <code>examples/neon-drive.vectorcraft</code></sub>
</p>

> [!NOTE]
> **A ArtCraft é uma comunidade de artistas de todos os tipos.** Digital, generativa, música,
> games &mdash; se você cria coisas, você é um de nós. **[Venha dar um oi no Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#um-passeio">Um passeio</a> ·
  <a href="#feito-no-vectorcraft">Feito no VectorCraft</a> ·
  <a href="#por-que-o-vectorcraft">Por que o VectorCraft</a> ·
  <a href="#início-rápido">Início rápido</a> ·
  <a href="#status">Status</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="#os-crafting-apps">Os Crafting Apps</a> ·
  <a href="#licença-e-créditos">Licença</a>
</p>

## Um passeio

<table>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/shot-2-ribbons.png" alt="Três fitas de mesclagem ao vivo recortadas pela prancheta, uma selecionada mostrando seus demarcadores-chave; o painel Camadas lista o grupo de recorte, as mesclagens e os dois demarcadores-chave da mesclagem selecionada" width="100%">
  <p align="center"><sub><b>Mesclagens ao vivo e Camadas</b>: demarcadores-chave editáveis, cor suave, cada objeto uma linha</sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/shot-4-bezier.png" alt="Ferramenta Seleção Direta mostrando pontos de ancoragem e alças de Bézier em uma lua crescente feita com Pathfinder, com a barra de tarefas contextual abaixo" width="100%">
  <p align="center"><sub><b>Caneta e Seleção Direta</b>: âncoras e alças de Bézier de verdade, mais uma barra de tarefas contextual</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/shot-5-perspective.png" alt="Duas fachadas de prédios iluminadas desenhadas nos planos esquerdo e direito de uma grade de perspectiva de dois pontos ao pôr do sol, com a ferramenta Seleção de Perspectiva e o widget de troca de plano" width="100%">
  <p align="center"><sub><b>Grade de Perspectiva</b>: a arte presa aos planos continua editável em perspectiva · <code>examples/perspective-city.vectorcraft</code></sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/shot-3-sheet.png" alt="Quatro pranchetas no tema claro: Pathfinder, Malha de Gradiente, Repetição radial e Distorção de Envelope" width="100%">
  <p align="center"><sub><b>Várias pranchetas, tema claro</b>: Pathfinder · Malha de Gradiente · Repetição radial ao vivo · Distorção de Envelope · <code>examples/feature-sheet.vectorcraft</code></sub></p>
</td>
</tr>
</table>

## Feito no VectorCraft

Cada peça abaixo foi feita inteiramente pela API de comandos do VectorCraft, a mesma que o servidor MCP
expõe aos agentes, e exportada pelo próprio renderizador do VectorCraft. Os arquivos-fonte estão em
[`examples/`](examples).

<table>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/art-neon-drive.png" alt="Pôster synthwave Neon Drive: um sol laranja listrado se pondo entre montanhas roxas sobre uma grade rosa brilhante" width="100%">
  <p align="center"><sub><b>Neon Drive</b>: pôster synthwave com texto e grade brilhantes</sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/dusk-poster.png" alt="Pôster Dusk: céu em gradiente com estrelas e pássaros, um sol brilhante atrás de camadas de montanhas roxas e pinheiros" width="100%">
  <p align="center"><sub><b>Dusk</b>: céu em gradiente, sol brilhante, montanhas em camadas</sub></p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
  <img src="docs/images/art-ribbons.png" alt="Mesclagens ao vivo: três fitas largas indo do amarelo ao rosa e do verde-azulado ao roxo, cruzando um fundo escuro" width="100%">
  <p align="center"><sub><b>Mesclagens ao vivo</b>: 70 passos, cor suave, eixos editáveis</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/art-repeat.png" alt="Mandala com Repetição radial: pétalas verde-azuladas em volta de um centro coral, cercadas por pontos amarelos" width="100%">
  <p align="center"><sub><b>Repetição radial</b>: uma mandala ao vivo</sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/art-envelope.png" alt="Distorção de Envelope: listras de arco-íris e a palavra WARP curvadas como uma bandeira tremulando" width="100%">
  <p align="center"><sub><b>Distorção de Envelope</b>: texto listrado deformado em uma bandeira</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/art-mesh.png" alt="Malha de Gradiente: três esferas suavemente sombreadas em roxo, rosa e ciano sobre fundo escuro" width="100%">
  <p align="center"><sub><b>Malha de Gradiente</b>: esferas sombreadas</sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/art-pathfinder.png" alt="Pathfinder: uma lua crescente em gradiente roxo e três estrelas laranja sobre fundo pêssego" width="100%">
  <p align="center"><sub><b>Pathfinder</b>: uma lua crescente e estrelas feitas com operações booleanas exatas</sub></p>
</td>
</tr>
</table>

## Por que o VectorCraft

- **Familiar.** Layout, ferramentas, menus, painéis e atalhos do Illustrator: Caneta, Seleção Direta,
  Pathfinder, Guias Inteligentes, Aparência, Amostras, Camadas e mais. Você já sabe usar.
- **Rápido.** Renderização SIMD multithread fora da thread da interface. 20.000 formas renderizam em cerca de 27 ms na
  resolução retina completa, enquanto a interface se mantém a 120 fps.
- **Robusto.** Operações booleanas exatas em curvas (nada de "não é possível executar a operação"), desfazer ilimitado com
  compartilhamento estrutural e ida e volta de arquivos testada por propriedades.
- **Aberto.** Um formato nativo documentado (`.vectorcraft`, JSON), SVG de primeira classe, importação e exportação de PDF (e
  `.ai` compatível com PDF), exportação PNG/JPEG/WebP, Exportar para Telas, e abertura de SVGZ,
  modelos, GIF, TIFF e BMP.
- **Nativo para agentes.** Todo item de menu, gesto de ferramenta, painel e caixa de diálogo pode ser controlado por um
  canal de controle JSON e por um **servidor MCP**, então o Claude e outros agentes podem desenhar, editar e exportar
  como uma pessoa faria.
- **Em todo lugar.** Um único código para os apps desktop e a mesma interface no navegador.

## Início rápido

```sh
git clone https://github.com/storytold/vectorcraft
cd vectorcraft

cargo run --release -p vectorcraft                          # app desktop
cargo run --release -p vectorcraft -- examples/dusk-poster.vectorcraft
cargo run --release -p vectorcraft -- --control 7979        # + canal de controle JSON
cargo run --release -p vectorcraft-cli -- mcp               # servidor MCP (stdio)
cargo run --release -p vectorcraft-cli -- run --in examples/ribbons.vectorcraft --export out.pdf   # lote sem interface
cargo run --release -p vectorcraft-cli -- bench examples/neon-drive.vectorcraft                   # tempo de renderização
cargo xtask bundle                                        # dist/VectorCraft.app (macOS)
cd apps/vectorcraft-web && trunk build --release            # build web → dist/web
cargo xtask ci                                            # fmt, clippy, testes, camadas, wasm, nomes de fornecedores
```

As fontes japonesas vêm do [storytold/craft-fonts](https://github.com/storytold/craft-fonts), uma entrada opcional
de build (as releases sempre usam): `CRAFT_FONTS_DIR="$PWD/../craft-fonts" cargo run --release -p vectorcraft` (um caminho absoluto).
Sem ele, o texto em japonês usa as fontes instaladas no sistema. Veja [`docs/development.md`](docs/development.md#fonts-craft-fonts-optional-build-input).

Em máquinas com duas placas de vídeo, o VectorCraft renderiza por padrão na de economia de energia (integrada) no
Windows e no macOS, e naquela em que o desktop roda no Linux. Para escolher, use **Preferências › Desempenho ›
Processador Gráfico** e reinicie. Se uma placa de vídeo não conseguir mostrar a janela, o VectorCraft reinicia na
próxima. Para escolher ao iniciar o app, defina `WGPU_POWER_PREF=high` (ou `low`), ou `WGPU_ADAPTER_NAME` com parte
do nome dela, como `WGPU_ADAPTER_NAME=nvidia` (veja [`docs/development.md`](docs/development.md#desktop-graphics-processor)).

No Wayland nativo, o winit 0.30 não entrega arquivos arrastados. Para abrir um SVG, use Arquivo › Abrir;
para inserir arte no documento atual, copie e cole o arquivo em um gerenciador de arquivos. Para arrastar e soltar
arquivos, defina **Preferências › Desempenho › Servidor de Exibição Linux** como **X11 (XWayland)** e reinicie, ou inicie
o app com `WAYLAND_DISPLAY= vectorcraft`: a janela então abre pelo XWayland, onde soltar arquivos funciona
(veja [`docs/development.md`](docs/development.md#linux-wayland-and-x11)).

No Linux com KDE Plasma 6.3 ou superior no Wayland, a caneta de uma mesa digitalizadora move o cursor, mas o VectorCraft ainda não
responde a ela (#491). Abra a janela pelo XWayland, com a mesma preferência ou `WAYLAND_DISPLAY= vectorcraft` (veja
[`docs/development.md`](docs/development.md#linux-wayland-and-x11)).

### Use pelo Claude Code e outros agentes

Registre o servidor MCP no Claude Code:

```sh
claude mcp add vectorcraft -- /path/to/vectorcraft-cli mcp
```

Para limitar um agente aos arquivos de um projeto, informe as pastas que ele pode ler e gravar (as mesmas flags do PhotoCraft):

```sh
claude mcp add vectorcraft -- /path/to/vectorcraft-cli mcp --automation-read-root /work/project --automation-write-root /work/project
```

Os detalhes estão em [`docs/mcp.md`](docs/mcp.md) e [`docs/control-protocol.md`](docs/control-protocol.md).

Para a build experimental e sem suporte para Windows 7 de 64 bits, veja as [instruções para Windows 7](docs/windows7.md).

## Status

O VectorCraft está em desenvolvimento ativo. O [**ROADMAP.md**](ROADMAP.md) tem a fase, os números por dimensão
e os próximos passos; [`docs/target-app-parity.md`](docs/target-app-parity.md), a avaliação completa de paridade; e
[`docs/gaps.md`](docs/gaps.md), a lista priorizada do que falta.

**Onde estamos (10/10/2026): alpha.** Cerca de 88% dos itens de menu, ferramentas, efeitos e formatos do Illustrator 2026 existem
(92,5% dos itens de menu fazem algo), a profundidade dos recursos é de ~75%, e estimamos ~65% de "pronto para trabalho real" para um ilustrador comum (~62% considerando
todo o Illustrator): a ilustração vetorial
do dia a dia está perto de ser usável: ferramentas de desenho e de demarcadores,
Pathfinder e Construtor de Formas, pintura, gradientes, aparência e transparência, texto com estilos, encadeamento e layout bidirecional para hebraico/árabe, e
arquivos (SVG, PDF e `.ai` compatível com PDF com PDF/X, `.ai` legado versão 7 mantendo camadas, grupos e texto, EPS, DXF, EMF/WMF, formatos raster, exportação PSD e importação PSD/PSB como imagem mesclada, Imprimir, Empacotar).
Documentos do Affinity (`.af` do Affinity 3, `.afdesign`, `.afpub` e, pelo conteúdo, `.afphoto` do Affinity 1 e 2) abrem
e são inseridos nativamente: camadas, grupos, pranchetas e páginas, curvas e formas, preenchimentos, gradientes e traçados, recorte
e máscaras, texto e imagens, com o que não veio (efeitos, ajustes, pincéis, páginas-mestre…) listado no
aviso de importação; um arquivo cujos dados nativos não podem ser lidos abre como a prévia incorporada, explicando o motivo. O VectorCraft
não grava arquivos do Affinity. A validação atual de `.af` inclui 33 arquivos fixados, salvar/recarregar nativo
e exportação SVG/PDF/PSD de todas as pranchetas, com correções para pranchetas do Affinity 3, JPEGs com origem e trechos de texto.
[Escopo e limites](crates/affinity/README.md); [auditoria das fontes e lacunas restantes](docs/affinity-validation.md).
A interface
está em inglês, alemão, japonês, coreano, vietnamita, chinês tradicional e simplificado, espanhol, francês, húngaro, italiano, polonês, russo e ucraniano (e tcheco e português do Brasil nos menus);
[localization-parity.md](docs/localization-parity.md) tem os detalhes.
As notas são autoavaliadas comparando nosso código com a documentação pública do Illustrator;
[target-app-parity.md](docs/target-app-parity.md#how-this-was-measured-2026-10-10) explica o quanto confiar nelas.

**O que falta:**
- troca confiável dos próprios arquivos `.ai` do Illustrator (estrutura de camadas em arquivos reais; os dados de edição do Illustrator não são gravados);
- uma revisão de fidelidade de interação cobrindo os modificadores e pequenos comportamentos de cada ferramenta;
- 3D e Materiais além da Revolução ao vivo inicial (Extrusão e Chanfro, Inflar, Girar, materiais);
- cerca de metade dos efeitos raster no estilo Photoshop (28 de 57 ainda faltam; Granulação de Filme está disponível em Artístico) e a Galeria de Efeitos;
- composição CJK para texto vertical (o texto vertical em si tem suporte inicial, com interface em japonês);
- scripts, e o restante de Variáveis (tipos imagem e gráfico, importação de conjuntos de dados);
- recursos de IA generativa.

**Para onde vamos:** o próximo passo é a revisão de fidelidade de interação, arquivos `.ai` de usuários reais e estabilidade na inicialização,
junto com o pacote de efeitos raster; depois texto, as novidades do Illustrator 2026 e 3D. A lista priorizada está em
[`docs/gaps.md`](docs/gaps.md).

**Workspace:** `crates/{geom, color, doc, pathops, text, effects, three-d, trace, brush, render, svg, pdf, eps, cad, metafile, format, tools, engine, ui-egui, mcp, testkit}`
e `apps/{vectorcraft, vectorcraft-cli, vectorcraft-web}`. O frontend egui é um crate separado, então
a interface pode ser trocada sem mexer no motor.

As regras para agentes e colaboradores (clean-room, política de recursos, nenhum panic em código publicado, critérios de qualidade) estão em
[`AGENTS.md`](AGENTS.md); [`docs/development.md`](docs/development.md#robustness-vectorcraft-never-crashes)
explica como o VectorCraft evita travar, e [`docs/releasing.md`](docs/releasing.md), como as releases são compiladas,
assinadas e publicadas. Todos os recursos incluídos estão listados com suas licenças em [`ASSETS.md`](ASSETS.md).

## Downloads

**Novo no VectorCraft?** Baixe pela [página do VectorCraft no getartcraft.com](https://getartcraft.com/apps/vectorcraft). É o jeito mais fácil de instalar.

**Quer uma build ou formato específico?** No GitHub, a [release mais recente](https://github.com/storytold/vectorcraft/releases/latest) tem todas as builds listadas abaixo, e [todas as releases](https://github.com/storytold/vectorcraft/releases) tem as versões anteriores e suas notas. `<ver>` nos nomes dos arquivos é o número da versão, e `SHA256SUMS.txt` lista um checksum para cada arquivo.

### Windows

| Build | Instalador | Portátil |
|---|---|---|
| x64 (Intel/AMD 64 bits) | `vectorcraft-<ver>-windows-x64.msi` | `vectorcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon e outros PCs ARM) | `vectorcraft-<ver>-windows-arm64.msi` | `vectorcraft-<ver>-windows-arm64-portable.zip` |
| x86 (32 bits) | `vectorcraft-<ver>-windows-x86.msi` | `vectorcraft-<ver>-windows-x86-portable.zip` |

Instaladores e executáveis têm assinatura de código.

### macOS

| Build | Arquivo | Observações |
|---|---|---|
| App, universal (Apple silicon + Intel) | `vectorcraft-<ver>-macos-universal.dmg` | Assinado e notarizado |
| Ferramenta de linha de comando, universal | `vectorcraft-cli-<ver>-macos-universal.zip` | Assinada e notarizada |

### Linux

| Formato | x86_64 | aarch64 (ARM64) | Observações |
|---|---|---|---|
| AppImage | `vectorcraft-<ver>-linux-x86_64.AppImage` | `vectorcraft-<ver>-linux-aarch64.AppImage` | Roda em qualquer lugar; atualiza-se com o [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (arquivos `.zsync`) |
| Flatpak | `vectorcraft-<ver>-linux-x86_64.flatpak` | `vectorcraft-<ver>-linux-aarch64.flatpak` | Em sandbox; `flatpak install --user <arquivo>` |
| Debian/Ubuntu | `vectorcraft-<ver>-linux-x86_64.deb` | `vectorcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `vectorcraft-<ver>-linux-x86_64.rpm` | `vectorcraft-<ver>-linux-aarch64.rpm` | |
| Tarball | `vectorcraft-<ver>-linux-x86_64.tar.gz` | `vectorcraft-<ver>-linux-aarch64.tar.gz` | Descompacte onde quiser |

### FreeBSD

| Build | Arquivo |
|---|---|
| x86_64 | `vectorcraft-<ver>-freebsd-x86_64.tar.gz` |

### Web (WebAssembly)

| Build | Arquivo | Observações |
|---|---|---|
| Site estático | `vectorcraft-web-<ver>.zip` | Roda em um navegador moderno; hospede em qualquer servidor estático |

## Os Crafting Apps

O VectorCraft é um dos **Crafting Apps**: ferramentas criativas gratuitas e de código aberto da equipe
[ArtCraft](https://getartcraft.com/), cada uma escrita do zero em Rust e cada uma capaz de
funcionar sozinha.

| | App | Para que serve | Código | Saiba mais |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Edição de imagens: camadas, máscaras, texto e arquivos PSD de verdade | [GitHub](https://github.com/storytold/photocraft) | [Site](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | **Ilustração vetorial · você está aqui** | [GitHub](https://github.com/storytold/vectorcraft) | [Site](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Edição de vídeo, cor e som | [GitHub](https://github.com/storytold/filmcraft) | [Site](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Biblioteca de fotos e revelação de raw | [GitHub](https://github.com/storytold/lightcraft) | [Site](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Leitura, organização e proteção de PDFs | [GitHub](https://github.com/storytold/pdfcraft) | [Site](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Motion graphics e efeitos visuais | [GitHub](https://github.com/storytold/effectcraft) | [Site](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Diagramação e publicação | [GitHub](https://github.com/storytold/designcraft) | [Site](https://getartcraft.com/apps/designcraft) |

E o próprio [**ArtCraft**](https://getartcraft.com/), nosso estúdio de imagem e vídeo com IA para artistas que querem controle de verdade.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Entre na comunidade ArtCraft no Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Venha criar com a gente</h3>

<p align="center">
  Nosso Discord é onde artistas de todo tipo se encontram: gente que pinta, fotografa, desenha, edita filmes,
  faz tipografia, e gente que ainda está descobrindo o que gosta de criar. Mostre o que você está fazendo,
  peça ajuda, conte o que está quebrado ou o que você gostaria que essas ferramentas fizessem.
  Qualquer que seja seu meio e há quanto tempo você está nisso, você é bem-vindo aqui.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Os Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/vectorcraft">VectorCraft</a>
</p>

## Histórico de estrelas

[![Star History Chart](https://api.star-history.com/svg?repos=storytold/vectorcraft&type=Date&legend=top-left)](https://www.star-history.com/?repos=storytold%2Fvectorcraft&type=date&legend=top-left)

## Licença e créditos

O VectorCraft tem licença dupla [MIT](LICENSE-MIT) ou [Apache-2.0](LICENSE-APACHE), à sua escolha.
Copyright (c) 2026 ArtCraft Team e colaboradores do VectorCraft. Os avisos obrigatórios estão em [NOTICE](NOTICE).

Fontes, ícones, imagens e outros recursos incluídos mantêm suas próprias licenças abertas; cada um está listado
com autor, fonte e licença em [ASSETS.md](ASSETS.md). As builds de release também incorporam as
fontes do [craft-fonts](https://github.com/storytold/craft-fonts/blob/main/ATTRIBUTION.md) (famílias em japonês,
chinês simplificado e árabe; SIL Open Font License 1.1).

O ícone do app (um dragão gravado sobre o vermelho do VectorCraft, `#e8573f`) é arte original do proprietário; sua
paleta e seus arquivos estão em [`assets/app-icon/`](assets/app-icon/README.md).

O nome, o logotipo e as marcas ArtCraft em [`docs/brand/`](docs/brand/) são marcas registradas da
ArtCraft Team e não estão cobertos por esta licença. Só podem ser usados sem modificação, e apenas como
parte deste repositório e do VectorCraft, conforme [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Forks e versões modificadas devem removê-los.

<sub>Adobe, Photoshop, Illustrator, Premiere Pro, Lightroom, Acrobat, After Effects e InDesign são marcas comerciais ou registradas da Adobe Inc. nos Estados Unidos e/ou em outros países. O VectorCraft é um projeto independente e de código aberto, sem afiliação, patrocínio ou endosso da Adobe Inc.; esses nomes são usados só para descrever os fluxos de trabalho com que ele é compatível.</sub>

<p align="center">
  <sub>Feito pela equipe e pela comunidade <a href="https://getartcraft.com/">ArtCraft</a>.</sub>
</p>
