# Sway Tokyo Night 🌃

Uma configuração personalizada do Fedora Sway baseada na paleta Tokyo Night Storm.

O projeto reúne minhas configurações de desktop Linux, temas, wallpapers e scripts, com o objetivo de documentar e facilitar a reprodução desse ambiente em outras instalações.

## Componentes

| Componente | Configuração |
|---|---|
| Window Manager | Sway |
| Barra de status | Waybar |
| Terminal | Foot |
| Launcher | Rofi |
| Notificações | Dunst |
| Bloqueio de tela | Swaylock |
| Tema GTK | Tokyo Night Dark Compact Storm |
| Ícones | Papirus Dark |
| Cursor | Bibata Modern Ice |

## Ambiente de referência

- Fedora Linux
- Sway 1.12
- Waybar 0.15.0
- Foot 1.28.0
- Tokyo Night GTK - Dark Compact Storm

## Estrutura

- `configs/`: configurações dos aplicativos.
- `scripts/`: scripts personalizados.
- `themes/`: tema GTK.
- `wallpapers/`: wallpapers Tokyo Night.
- `system/`: configurações auxiliares do sistema.
- `packages/`: inventário de aplicativos Flatpak.
- `inventory/`: inventário RPM e informações do sistema.
- `third-party/`: créditos e licenças externas.

## Instalação manual

Clone o repositório e entre na pasta `Sway-Tokyo-Night`.

Antes de instalar, faça backup de suas configurações existentes.

Copie as pastas `sway`, `waybar`, `foot`, `rofi`, `dunst`, `gtk-3.0` e `gtk-4.0`, de `configs/` para `~/.config/`.

Copie as três variantes do tema GTK de `themes/gtk/` para `~/.themes/`.

Copie `wallpapers/tokyo-night/` para `~/.local/share/wallpapers/`.

Instale o script de captura com permissão de execução em `~/.local/bin/screenshot-menu`.

Valide a configuração usando `sway -C -c ~/.config/sway/config` antes de iniciar uma nova sessão.

## Dependências externas

Papirus-Dark e Bibata-Modern-Ice são componentes utilizados no ambiente original, mas não estão incluídos neste repositório.

As ferramentas necessárias para os atalhos e módulos do sistema devem ser instaladas separadamente.

Os inventários registram os pacotes presentes na instalação original e não devem ser tratados como listas universais de dependências.

## Observações

- Os nomes das saídas de vídeo podem variar entre computadores.
- Os caminhos dos wallpapers devem existir na instalação de destino.
- O arquivo em `system/swaylock/` é uma referência da configuração original.
- A configuração PAM do sistema não é fornecida nem substituída automaticamente.
- Revise os comandos e módulos antes de utilizar o ambiente em outra máquina.

## Créditos e licenças

As configurações e scripts próprios deste projeto são disponibilizados sob a licença MIT.

Os componentes de terceiros mantêm suas respectivas licenças:

- Tokyo Night GTK Theme: GPL-3.0.
- Tokyo Night Wallpapers: MIT.

Consulte `third-party/SOURCES.md` para os links, créditos e informações adicionais.

## Autor

Vitor Presot

GitHub: https://github.com/VitorPresot
