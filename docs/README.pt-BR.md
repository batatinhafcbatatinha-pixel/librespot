[![Build Status](https://github.com/librespot-org/librespot/workflows/build/badge.svg)](https://github.com/librespot-org/librespot/actions)
[![Gitter chat](https://badges.gitter.im/librespot-org/librespot.png)](https://gitter.im/librespot-org/spotify-connect-resources)
[![Crates.io](https://img.shields.io/crates/v/librespot.svg)](https://crates.io/crates/librespot)

Os mantenedores atuais estão [listados no GitHub](https://github.com/orgs/librespot-org/people).

# librespot

[English](../README.md) | **Português (Brasil)**

*librespot* é uma biblioteca cliente de código aberto para o Spotify. Ela permite que aplicativos usem o serviço do Spotify para controlar e tocar músicas por vários backends, e para atuar como receptor Spotify Connect. É uma alternativa ao `libspotify` oficial, de código fechado e [agora descontinuado](https://pyspotify.mopidy.com/en/latest/#libspotify-s-deprecation). Além disso, ela vai oferecer recursos extras que não existem na biblioteca oficial.

_Nota: o librespot só funciona com Spotify Premium. Isso vai continuar assim. Não daremos suporte a nenhum recurso que torne o librespot compatível com contas gratuitas, como pulos limitados e anúncios._

## Início rápido
Estamos disponíveis no [crates.io](https://crates.io/crates/librespot) como o pacote _librespot_. Basta executar `cargo install librespot` para instalar o librespot no seu sistema. Consulte a wiki para mais informações e [opções de uso](https://github.com/librespot-org/librespot/wiki/Options).

Depois de instalar, você pode executar o librespot pela CLI com um comando como `librespot -n "Librespot Speaker" -b 160` para criar um alto-falante chamado _Librespot Speaker_ com áudio de 160 kbps.

## Este fork
Como o original de [plietar](https://github.com/plietar/) não é mais mantido ativamente, esta organização e este repositório foram criados para que o projeto possa ser mantido e atualizado no futuro.

# Documentação
A documentação ainda está em andamento, e contribuições são bem-vindas!

Há uma documentação breve sobre como o protocolo funciona na pasta [docs](https://github.com/librespot-org/librespot/tree/master/docs).

O [COMPILING.md](https://github.com/librespot-org/librespot/blob/master/COMPILING.md) traz instruções detalhadas para configurar um ambiente de desenvolvimento e compilar o librespot. Mais informações gerais de uso e compilação estão na [wiki](https://github.com/librespot-org/librespot/wiki).
O [CONTRIBUTING.md](https://github.com/librespot-org/librespot/blob/master/CONTRIBUTING.md) também traz nossas diretrizes de contribuição.

Se você quiser entender melhor como o librespot funciona no geral, a melhor forma é simplesmente ler o código e tirar suas dúvidas na nossa [sala do Gitter](https://gitter.im/librespot-org/spotify-connect-resources).

# Issues e discussões
**Começamos recentemente a usar as discussions do GitHub para perguntas gerais e pedidos de recursos, porque são um meio mais natural para esses casos e permitem votar para priorizar o desenvolvimento. Dê uma olhada [aqui](https://github.com/librespot-org/librespot/discussions). Bugs e problemas da biblioteca em si ainda devem ser relatados como issues.**

Se você encontrar um bug ao usar o librespot, procure nas issues existentes antes de abrir uma nova. É provável que já tenhamos encontrado o problema e dado uma solução. Se não, abra uma nova e, quando possível, inclua o backtrace que o librespot gera ao travar, junto com qualquer coisa que nos ajude a reproduzir o problema, por exemplo o URI do Spotify da música que causou a falha.

# Compilação
Abaixo há um roteiro rápido do processo de build; um guia de compilação detalhado está [aqui](https://github.com/librespot-org/librespot/blob/master/COMPILING.md).

## Dependências adicionais
Passamos recentemente a usar o [Rodio](https://github.com/tomaka/rodio) para reprodução de áudio por padrão, então no macOS e no Windows você deve conseguir simplesmente clonar e compilar o librespot (com o comando abaixo).
No Linux, você precisará executar os comandos adicionais abaixo, conforme a sua distro.

No Debian/Ubuntu, o comando a seguir instala essas dependências:
```shell
sudo apt-get install build-essential libasound2-dev
```

No Fedora, o comando a seguir instala essas dependências:
```shell
sudo dnf install alsa-lib-devel make gcc
```

Atualmente o librespot oferece a seguinte seleção de [backends de áudio](https://github.com/librespot-org/librespot/wiki/Audio-Backends):
```
Rodio (default)
ALSA
GStreamer
PortAudio
PulseAudio
JACK
JACK over Rodio
SDL
Pipe
Subprocess
```
Consulte o [COMPILING.md](../COMPILING.md) para informações detalhadas sobre as dependências de backends de TLS, áudio e discovery, ou a entrada [Compiling](https://github.com/librespot-org/librespot/wiki/Compiling#general-dependencies) da wiki para dependências específicas de cada backend.

Depois de instalar as dependências e clonar este repositório, você pode compilar o *librespot* com os recursos padrão usando o Cargo.
```shell
cargo build --release
```

Por padrão, isso compila com native-tls (TLS do sistema), backend de áudio rodio e discovery libmdns. Veja o [COMPILING.md](../COMPILING.md) para informações sobre como escolher outros backends de TLS, áudio e discovery.

# Pacotes

O librespot também está disponível pelos sistemas de pacotes oficiais de vários sistemas operacionais, como Linux, FreeBSD e NetBSD. O [Repology](https://repology.org/project/librespot/versions) dá uma boa visão geral.

[![Packaging status](https://repology.org/badge/vertical-allrepos/librespot.svg)](https://repology.org/project/librespot/versions)

## Uso
Há um programa de exemplo que implementa um receptor Spotify Connect headless.
Depois de compilar o *librespot*, execute-o assim:
```shell
target/release/librespot --name DEVICENAME
```

O exemplo acima é mínimo. Aqui vai um mais completo:
```shell
target/release/librespot -n "Librespot" -b 320 -c ./cache --enable-volume-normalisation --initial-volume 75 --device-type avr
```
O comando acima cria um receptor chamado ```Librespot```, com bitrate de 320 kbps, volume inicial de 75%, normalização de volume ativada, e o dispositivo aparece no app como um receptor de áudio/vídeo (Audio/Video Receiver). Uma pasta chamada ```cache``` será criada/usada no diretório atual para guardar dados de áudio e credenciais em cache.

A lista completa de opções de execução está [aqui](https://github.com/librespot-org/librespot/wiki/Options).

_Atenção: ao usar o recurso de cache, um blob de autenticação da sua conta é armazenado no diretório de cache. Por segurança, recomendamos definir as permissões do diretório de cache como `700`._

## Contato
Apareça no Gitter se precisar de ajuda ou quiser ajudar:
https://gitter.im/librespot-org/spotify-connect-resources

## Aviso legal
Usar este código para se conectar à API do Spotify provavelmente é proibido por eles.
Use por sua conta e risco.

## Licença
Tudo neste repositório é licenciado sob a licença MIT.

## Projetos relacionados
Esta é uma lista não exaustiva de projetos que usam ou modificaram o librespot. Se quiser incluir o seu, envie um PR.

- [librespot-golang](https://github.com/librespot-org/librespot-golang) - Um port do librespot em Go.
- [plugin.audio.spotify](https://github.com/marcelveldt/plugin.audio.spotify) - Um plugin do Kodi para o Spotify.
- [raspotify](https://github.com/dtcooper/raspotify) - Um cliente Spotify Connect que quase sempre simplesmente funciona™
- [Spotifyd](https://github.com/Spotifyd/spotifyd) - Um daemon UNIX enxuto baseado no librespot.
- [rpi-audio-receiver](https://github.com/nicokaiser/rpi-audio-receiver) - scripts fáceis de instalação no Raspbian para Spotifyd, Bluetooth, Shairport e outros receptores de áudio
- [Spotcontrol](https://github.com/badfortrains/spotcontrol) - Uma implementação em Go de um controlador Spotify Connect. Sem reprodução.
- [librespot-java](https://github.com/devgianlu/librespot-java) - Um port do librespot em Java.
- [ncspot](https://github.com/hrkfdn/ncspot) - Cliente Spotify multiplataforma com ncurses.
- [ansible-role-librespot](https://github.com/xMordax/ansible-role-librespot/tree/master) - Role do Ansible que compila, instala e configura o librespot.
- [Spot](https://github.com/xou816/spot) - Cliente Spotify nativo em Gtk/Rust para o desktop GNOME.
- [Snapcast](https://github.com/badaix/snapcast) - player de áudio multi-room sincronizado que usa o librespot como fonte de conteúdo do Spotify
- [MuPiBox](https://mupibox.de/) - Caixa de música portátil para Spotify e mídia local baseada em Raspberry Pi. Operada por touchscreen. Adequada para crianças e idosos.
- [RoPieee](https://ropieee.org) - Uma imagem de Raspberry Pi fácil de usar para soluções de streaming de áudio em rede.
