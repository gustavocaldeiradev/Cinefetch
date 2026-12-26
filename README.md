<p align="center"><img src="assets/cinefetch-logo.svg" width="88" alt="CineFetch"></p>

# CineFetch

**Filmes e séries no Windows, da pesquisa à biblioteca.**  
Find movies and TV shows, manage transfers and organise your library on Windows.

[Descarregar a última versão · Download latest release](https://github.com/gustavocaldeiradev/Cinefetch/releases/latest) · [Histórico · Changelog](CHANGELOG.md) · [English](#english)

## Português

O CineFetch reúne o catálogo do TMDB, as bibliotecas do Radarr e do Sonarr e a fila do qBittorrent numa aplicação para Windows x64. Este repositório reúne a documentação e as versões públicas do programa.

### CineFetch 2.0.0

| Área | O que podes fazer |
| --- | --- |
| Filmes e séries | Pesquisar no TMDB e adicionar títulos à biblioteca correspondente. |
| Episódios | Abrir uma temporada e escolher entre pesquisa automática, interativa ou por addons Stremio. |
| Fontes | Comparar qualidade, idioma, tamanho e seeds. Um traço indica que o addon não forneceu uma contagem válida. |
| Downloads | Acompanhar o progresso, iniciar ou parar transferências e manter a aplicação na área de notificação. |
| Jellyfin | Configurar a integração opcional com o teu servidor. |

### Torrentio para Stremio

O Torrentio é um addon opcional para filmes e séries. Copia o endereço do manifesto e abre Configurações → Stremio — Addons → Gerir addons. Cola o endereço e seleciona Adicionar addon. Volta a Configurações e seleciona Atualizar estado.

[https://torrentio.strem.fun/manifest.json](https://torrentio.strem.fun/manifest.json)

### Instalar a versão 2.0.0

1. Fecha a versão anterior, incluindo o ícone na área de notificação.
2. Extrai o [ZIP do instalador](https://github.com/gustavocaldeiradev/Cinefetch/releases/download/v2.0.0/CineFetch_2.0.0_Instalador_x64.zip) e executa `CineFetch_2.0.0_Setup_x64.exe`. Se preferires a [versão portátil](https://github.com/gustavocaldeiradev/Cinefetch/releases/download/v2.0.0/CineFetch_2.0.0_Windows_x64.zip), extrai o ZIP completo e abre `Iniciar.cmd`.
3. No primeiro arranque, mantém a ligação à Internet para descarregar os motores em falta. O Painel mostra o estado dos serviços antes de abrir Filmes.

O instalador 2.0.0 não tem assinatura digital. Usa apenas fontes e conteúdos para os quais tens autorização.

## English

CineFetch brings the TMDB catalogue, Radarr and Sonarr libraries, and the qBittorrent queue together on Windows x64. This repository hosts documentation and public releases.

### CineFetch 2.0.0

- Search TMDB and add movies or shows to the appropriate library.
- Browse seasons and run automatic, interactive or Stremio searches for individual episodes.
- Compare quality, language, size and seed counts. A dash means the addon supplied no valid count.
- Monitor transfers from the app and keep it running in the system tray. Connect Jellyfin optionally.

### Torrentio for Stremio

Torrentio is an optional addon for movies and TV shows. Copy the manifest URL and open Settings → Stremio — Addons → Manage addons. Paste the URL and select Add addon. Return to Settings and select Refresh status.

[https://torrentio.strem.fun/manifest.json](https://torrentio.strem.fun/manifest.json)

### Install version 2.0.0

1. Exit the previous version, including its system tray icon.
2. Extract the [installer ZIP](https://github.com/gustavocaldeiradev/Cinefetch/releases/download/v2.0.0/CineFetch_2.0.0_Instalador_x64.zip) and run `CineFetch_2.0.0_Setup_x64.exe`. For the [portable version](https://github.com/gustavocaldeiradev/Cinefetch/releases/download/v2.0.0/CineFetch_2.0.0_Windows_x64.zip), extract the entire ZIP and run `Iniciar.cmd`.
3. Stay online during first launch to download missing engines. The dashboard checks service status before opening Movies.

The 2.0.0 installer is unsigned. Use only sources and content you are authorised to access.
