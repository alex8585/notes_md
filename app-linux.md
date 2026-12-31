# Linux Apps (Arch Linux)

## Файлы, архивы и диски
| Программа | Источник | Описание |
| --- | --- | --- |
| **Double Commander** | Repo | Двухпанельный файловый менеджер |
| **Yazi** | Repo | Быстрый терминальный файловый менеджер на Rust |
| **7zip** / **unrar** | Repo | Архивация и распаковка |
| **Baobab** / **ncdu** / **dust** / **duf** | Repo | Анализ места на диске и ФС |
| **gparted** / **smartmontools** (`smartctl`) | Repo | Разделы дисков и диагностика S.M.A.R.T. |
| **Ventoy** (`ventoy-bin`) | AUR | Мультизагрузочные флешки для образов ОС |
| **FileZilla** | Repo | FTP/SFTP-клиент |
| **LocalSend** | Repo / Flatpak | Передача файлов по локальной сети без аккаунта |
| **gocryptfs** / **encfs** | Repo | Шифрование папок (`gocryptfs` — современная основа, `encfs` — legacy) |

## Бэкапы и синхронизация
| Программа | Источник | Описание |
| --- | --- | --- |
| **restic** | Repo | Быстрые зашифрованные бэкапы с дедупликацией |
| **Timeshift** | Repo | Системные снимки (rsync / Btrfs) перед обновлениями |
| **rsync** | Repo | Синхронизация и копирование файлов |
| **Syncthing** | Repo | Прямая P2P-синхронизация папок без облаков |

## Система, терминал и утилиты
| Программа | Источник | Описание |
| --- | --- | --- |
| **Kitty** / **Konsole** | Repo | Терминальные эмуляторы |
| **Zellij** | Repo | Терминальный мультиплексор (на Rust) |
| **atuin** / **starship** | Repo | История команд и оформление промпта |
| **zoxide** / **fzf** / **ripgrep** (`rg`) | Repo | Умный `cd`, нечёткий поиск и быстрый поиск по файлам |
| **bat** / **eza** / **fd** / **tree** / **jq** | Repo | Замены `cat`, `ls`, `find`, `tree` и работа с JSON |
| **wl-clipboard** | Repo | Работа с буфером обмена в Wayland (`wl-copy`, `wl-paste`) |
| **fastfetch** | Repo | Быстрый вывод информации о системе и железе |
| **pacman-contrib** | Repo | Утилиты обслуживания Arch (`paccache`, `checkupdates`, `pactree`) |
| **btop** / **htop** / **atop** / **procs** | Repo | Мониторинг процессов и ресурсов в терминале |
| **Mission Center** | Repo / Flatpak | Наглядный GUI-монитор ресурсов (в стиле Windows 11) |
| **Psensor** | Repo | Графический мониторинг температур датчиков |
| **Flatseal** | Repo / Flatpak | Управление правами Flatpak-песочницы (опционально) |
| **stow** | Repo | Управление симлинками (удобно для dotfiles) |

## Браузеры, связь и сеть
| Программа | Источник | Описание |
| --- | --- | --- |
| **Firefox** | Repo / Flatpak | Основной браузер |
| **Google Chrome** | AUR | Браузер от Google |
| **Telegram Desktop** | Repo | Мессенджер |
| **Viber** | AUR | Мессенджер |
| **qBittorrent** | Repo | Торрент-клиент |
| **RustDesk** | Repo (`rustdesk-bin` в AUR) | Open-source удалённый доступ |
| **Remmina** | Repo | Клиент удалённого рабочего стола (RDP, VNC, SSH) |
| **WireGuard** (`wireguard-tools`) | Repo | Лёгкий и быстрый VPN |
| **tcpdump** / **nmap** / **mtr** | Repo | Сниффер трафика, сканирование сети и маршрутов |
| **openssh** / **wget** / **xh** / **tor** | Repo | SSH, загрузка, HTTP-клиент и Tor |

## Мультимедиа и графика
| Программа | Источник | Описание |
| --- | --- | --- |
| **VLC** / **mpv** | Repo | Видеоплееры |
| **OBS Studio** | Repo | Запись экрана и стриминг |
| **Kdenlive** | Repo | Полноценный open-source видеоредактор |
| **LosslessCut** | Flatpak / AUR | Быстрая резка видео/аудио без перекодирования |
| **ffmpeg** | Repo | Консольная обработка, конвертация и монтаж медиа |
| **yt-dlp** | Repo | Загрузка видео и аудио из сети в терминале |
| **GIMP** / **Inkscape** | Repo | Растровый и векторный графические редакторы |
| **ImageMagick** (`magick`) | Repo | Консольная обработка и пакетные операции с картинками |
| **Gwenview** | Repo | Просмотрщик изображений |
| **Flameshot** / **Spectacle** | Repo | Скриншоты и аннотации |

## Офис и документы
| Программа | Источник | Описание |
| --- | --- | --- |
| **LibreOffice** (`libreoffice-fresh`) | Repo | Офисный пакет |
| **Okular** / **Evince** | Repo | Просмотр PDF и документов (с аннотациями) |
| **pdfarranger** | Repo | Лёгкое объединение, разделение и поворот страниц PDF |

## Разработка, контейнеры и виртуализация
| Программа | Источник | Описание |
| --- | --- | --- |
| **Neovim** (**LazyVim**) / **Vim** | Repo / Config | Редакторы кода |
| **Git** / **lazygit** / **tig** / **git-delta** / **github-cli** | Repo | Git, TUI-клиент и работа с GitHub |
| **OpenCode** | Repo | CLI AI-агент для разработки |
| **Bruno** | Flatpak / AUR | Лёгкий оффлайн API-клиент (замена Postman) |
| **DBeaver** | Repo / Flatpak | Универсальный GUI-клиент для БД |
| **Ansible** | Repo | Автоматизация настройки серверов по SSH |
| **entr** | Repo | Запуск команд при изменении файлов |
| **phpactor** | AUR | Языковой сервер (LSP) для PHP |
| **Docker** / **docker-compose** / **lazydocker** | Repo | Контейнеры и TUI-управление |
| **QEMU** / **virt-manager** | Repo | Виртуализация и управление ВМ |
| **PHP** / **Composer** / **npm** / **esbuild** / **prettier** | Repo | Веб-разработка и сборка |
| **CMake** / **Python pip** | Repo | Сборка и пакеты |
| **Meld** | Repo | Визуальное сравнение файлов и папок |