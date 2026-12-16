# ROMdex

**Gerenciador de ROMs e scraper de midias para RetroBat, LaunchBox e Playnite.** Identifica cada jogo, baixa textos, capas, caixas 3D, logos, videos e manuais, organiza tudo por sistema e leva a sua colecao de um frontend para outro sem perder nada. Interface escura estilo console.

## O que o ROMdex faz

- **Scraper de 7 fontes**: ScreenScraper, LaunchBox, IGDB, TheGamesDB, Steam, SteamGridDB e ArcadeItalia, com ordem configuravel por tipo de sistema (consoles, arcade e PC).
- **Reconhece a ROM** pelo nome do arquivo, por partes do nome ou pela assinatura do arquivo (CRC/MD5/SHA1).
- **Fila de revisao** para os jogos sem certeza: voce escolhe o resultado certo ou procura com outro nome.
- **Edicao manual** de todos os textos e midias de cada jogo.
- **Jogos ocultos**: BIOS, ZZZ(notagame) e arquivos de sistema somem sozinhos da lista, no ROMdex e no frontend; voce tambem oculta o que quiser e pode ver ou devolver tudo quando quiser.
- **Traducao por IA** das descricoes para o portugues, local (LM Studio, Ollama) ou na nuvem.
- **Videos** cortados e convertidos, com aceleracao pela placa NVIDIA.
- **Caixas 3D** montadas a partir da capa 2D, com modelos de Steam, Switch, Switch 2, PlayStation e arcade.
- **Tres bibliotecas**: busca e grava direto no RetroBat, no LaunchBox ou no Playnite.
- **Migracao entre frontends**: RetroBat/EmulationStation, Pegasus, LaunchBox, Playnite e Lutris, em qualquer direcao, com opcao de **links** para varios frontends usarem as mesmas midias sem ocupar espaco de novo.
- **Interface escura estilo console**, que se ajusta de 1366x768 ate 4K com escala do Windows.
- **Seguranca**: copia de seguranca dos arquivos do frontend antes de gravar, e nada e apagado sem confirmacao.

> Inspirado no ARRM (Another Recalbox ROM Manager). O ROMdex nasceu com o nome **Vitrine**: as pastas de configuracao continuam com esse nome, para quem ja usava nao perder nada.

## Baixar e primeiro uso

1. Baixe a versao mais recente em https://github.com/sagaopc/ROMdex/releases/latest - pegue o `ROMdex-windows.zip`, extraia e abra o `ROMdex.exe`. Nao precisa instalar nem ter Python (Windows 64 bits).
2. Na primeira vez ele procura o RetroBat sozinho. Se nao achar, ou se voce usa LaunchBox ou Playnite, escolha a biblioteca no botao do alto a esquerda.
3. Em **Configuracoes > Fontes**, preencha as contas que quiser usar. LaunchBox, Steam e ArcadeItalia funcionam sem conta.
4. Feche o frontend (RetroBat, LaunchBox/Big Box) e clique em **Buscar dados**. Escolha os jogos, os textos e as midias e clique em **Comecar**.
5. Os jogos que nao forem reconhecidos com certeza vao para **Revisar**.

## Funcoes em detalhe

### Busca de dados (scraper)

| Fonte | Para que | Conta |
|---|---|---|
| ScreenScraper | Consoles e arcade; reconhece a ROM pelo arquivo; textos em portugues, videos, manuais | Usuario gratis + credenciais de desenvolvedor |
| LaunchBox | Consoles, PC e arcade; capas 2D/3D, logos, fanart, video | Nao precisa (banco baixado uma vez) |
| IGDB | Consoles e PC | Client ID/Secret gratis |
| TheGamesDB | Consoles | Chave de API |
| Steam | Jogos de PC, descricao em portugues, trailers | Nao precisa |
| SteamGridDB | Capas verticais, logos e fundos da comunidade | Chave gratis |
| ArcadeItalia | Arcade/MAME pelo nome da ROM | Nao precisa |

- **Textos**: nome, descricao, data de lancamento, desenvolvedora, publicadora, generos, jogadores e nota.
- **Midias**: capa, caixa 3D, logo (marquee), screenshot, titulo, fanart, video e manual.
- **Prioridade**: a primeira fonte que tiver o dado ganha e as outras completam o que faltar. Descricao ja em portugues tem preferencia.
- **Semelhanca minima** ajustavel (padrao 85%): acima dela o jogo e aceito sozinho, abaixo vai para a revisao.
- Opcoes para **pular jogos completos**, **substituir ou manter** o que ja existe e **baixar so textos** ou **so midias**.

### Revisao

Lista os jogos com resultado incerto, mostra os candidatos de cada fonte lado a lado e deixa voce usar o resultado certo, procurar com outro nome ou pular.

### Edicao manual

Clique num jogo para abrir as abas **Informacoes**, **Descricao** e **Midias**. Da para mudar qualquer texto, trocar ou apagar cada midia (com **Salvar midias sozinho** ligado, a troca ja grava na hora; desligado, espera o **Salvar** ou Ctrl+S, que tambem grava os textos). O ROMdex lembra o sistema e o jogo em que voce estava, mesmo depois de buscar dados, recarregar ou fechar o programa. A visualizacao alterna entre **Capas** e **Lista**, com busca por nome.

### Jogos ocultos

- **Por padrao**, o que nao e jogo fica oculto: BIOS, entradas ZZZ(notagame) do MAME/FBNeo, programas de teste e de sistema, e instaladores nas pastas de jogos de PC. Da para desligar em **Configuracoes > Geral**.
- **Ocultar os selecionados**: botao **Ocultar**, clique direito ou Ctrl+H.
- **Ver os ocultos por enquanto**: botao **Ocultos**. Eles aparecem apagados.
- **Mostrar de novo**: selecione os ocultos e clique em **Mostrar de novo**. Um arquivo que o ROMdex escondeu sozinho e voce devolveu nao e escondido de novo.
- O oculto vale tambem no frontend (RetroBat, LaunchBox e Playnite). Na migracao, o que esta oculto continua oculto no destino (o Pegasus nao tem essa opcao).
- Ocultar nao apaga nada: o arquivo continua no disco e a busca de dados simplesmente pula os ocultos.

### Traducao por IA

Traduz as descricoes para o portugues, automaticamente depois da busca ou pelo botao **Traduzir com IA**. Funciona com qualquer servidor compativel com a API da OpenAI: **LM Studio** ou **Ollama** no seu PC (gratis), OpenAI, OpenRouter ou Gemini (com chave). Tem botao **Testar** nas configuracoes.

### Videos

- Trecho de ate 60 s em 720p e 5 Mbps (ajustavel), pulando a abertura.
- Fontes em ordem configuravel: ScreenScraper, LaunchBox, ArcadeItalia, Steam, IGDB e busca no YouTube.
- Usa a placa NVIDIA (NVENC) quando disponivel.
- O ffmpeg, o yt-dlp e o Deno sao baixados sozinhos na primeira vez.

### Caixas 3D

Monta caixas 3D a partir da capa 2D (no arcade, a partir do flyer):

| Modelo | Usado por padrao em |
|---|---|
| Caixa Steam (selo e lombada da Steam) | Windows/PC e recomps |
| Estojo Nintendo Switch | Switch |
| Estojo Switch 2 (bordas e tarja vermelhas, arte do jogo embaixo) | Switch 2 |
| Estojo azul PlayStation | PS4 e PS5 |
| Caixa arcade (flyer na frente, marquee em cima, titulo na lateral) | MAME, TeknoParrot, Naomi e outros |
| Caixa generica com a lombada na cor do console | Xbox e os demais |

- **Durante a busca**: se a fonte nao tiver caixa 3D, ela e montada com a capa baixada.
- **Botao Caixas 3D**: monta para os jogos que ainda nao tem, com previa e escolha do modelo por sistema.
- A capa 2D usada fica guardada para refazer a caixa depois sem baixar de novo.

### Bibliotecas: RetroBat, LaunchBox ou Playnite

O botao no alto a esquerda escolhe qual biblioteca a tela mostra e onde a busca grava. Busca, revisao, edicao e caixas 3D funcionam igual nas tres.

- **LaunchBox**: feche o LaunchBox e o Big Box antes de buscar, porque eles regravam os dados ao fechar.
- **Playnite**: a lista vem de uma extensao que o ROMdex instala. Com o Playnite aberto, ela exporta quando o ROMdex pede e recebe as mudancas sozinha, em lotes, sem travar o Playnite.

### Migracao entre frontends

Leva jogos, textos e midias entre RetroBat/EmulationStation, Pegasus, LaunchBox, Playnite e Lutris, em qualquer direcao, em tres passos: origem e destino; o que migrar (plataformas, campos, midias e como leva-las); previa e migracao com progresso na tela.

- **Links**: o destino usa o mesmo arquivo do frontend antigo, sem ocupar espaco de novo. Em discos diferentes e preciso o Modo de desenvolvedor do Windows; sem ele, a midia e copiada e o ROMdex avisa.
- **LaunchBox**: as plataformas entram organizadas nas categorias certas, e ha a opcao de usar a caixa 3D como capa da frente.
- Os arquivos do destino ganham copia de seguranca antes. As ROMs e os executaveis nao sao copiados.

## Seguranca

- **Sem servidor, sem telemetria, sem atualizacao escondida.** O ROMdex so conversa com as fontes de dados, com o GitHub (para baixar ffmpeg, yt-dlp e Deno) e com o servidor de traducao que voce configurar.
- **Ferramentas conferidas:** o ffmpeg, o yt-dlp e o Deno so sao usados se a soma SHA-256 bater com a publicada pelo proprio projeto; senao o arquivo e apagado.
- **Dados das fontes tratados como nao confiaveis:** so enderecos http/https sao baixados; o nome e a extensao dos arquivos sao limpos; manuais so sao gravados se forem PDF; ha limite de tamanho nos downloads.
- **Abrir pelo sistema** (botao nas midias) so abre imagens, videos e PDFs, nunca programas.
- **Chaves de API** ficam no seu config e so vao por https (a da traducao tambem pode ir para um servidor no seu PC ou na rede local).

## Onde ficam as coisas

- Configuracoes: `%APPDATA%\Vitrine\config.json`
- Cache (banco do LaunchBox, ferramentas de video): `%LOCALAPPDATA%\Vitrine`
- Copias de seguranca: no RetroBat, ao lado do gamelist; no LaunchBox, em `Data\Backups\Vitrine`

## Novidades

O que mudou em cada versao aparece na descricao de cada Release, em https://github.com/sagaopc/ROMdex/releases

---

Este repositorio tem apenas os downloads. O ROMdex e um programa de codigo fechado. Ele nao inclui jogos, ROMs nem BIOS: use as suas proprias copias. Os dados e midias vem das fontes listadas acima, sujeitos as regras de cada uma.
