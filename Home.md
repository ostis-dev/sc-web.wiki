Проект состоит из следующих приложений:
* accounts - управление аккаунтами пользователей
* [api](wiki/api) - api для ajax запросов обеспечивающих работу клиентской части
* nav - базовая навигация по сайту
* pacman - управление расширениями
* [repo](wiki/Приложение repo) - редактирование исходников БЗ

### Установка на Ubuntu
Создание папки, в которой будут установлены необходимые компоненты:

    mkdir ~/develop
    cd ~/develop

Для работы системы для начало необходимо установить программную реализацию sc-памяти и инструментальных средств для работы с ней.


**sc-machine**

Ссылка на проект: [https://github.com/deniskoronchik/sc-machine](https://github.com/deniskoronchik/sc-machine)

    git clone https://github.com/deniskoronchik/sc-machine.git sc-machine
    cd sc-machine

Установку необходимых зависимостей можно произвести с использованием скрипта:

    scripts/install_deps_ubuntu.sh
    
После этого можно собирать необходимые приложения. Для этой цели имеется скрипт:

    scripts/make_all.sh