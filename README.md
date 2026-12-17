## Сборка Debian пакета texlive-domaincoloring версии 0.05-1

Выбрана архитектура "all", т.к. пакет не требует сборки

Для автоматизации сборки используется debhelper

Исходники добавляются в корневую директорию:
`wget https://mirrors.ctan.org/systems/texlive/tlnet/archive/domaincoloring.tar.xz`
`wget https://mirrors.ctan.org/systems/texlive/tlnet/archive/domaincoloring.doc.tar.xz`

Основные файлы расширения устанавливаются в стандартную директорию
TeX Live в Debian:

`/usr/share/texlive/texmf-dist/tex/lualatex/domaincoloring/`

Документация устанавливается в:

`/usr/share/doc/texlive-domaincoloring/`

В родительской папке создается пакет: `texlive-domaincoloring_0.05-1_all.deb`
