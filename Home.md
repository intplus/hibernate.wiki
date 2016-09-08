#  Конфигурирование проекта

## Скачивание проекта

Перейдите на github страничку проекта https://github.com/intplus/hibernate

## Склонируйте проект

git clone https://github.com/intplus/hibernate.git
## Установка Tomcat

Скачайте инсталлятор

Core http://tomcat.apache.org/download-70.cgi#7.0.70

Разверните архив. При желании скопируйте в удобное для вас место на диске.

## Установка PostgreSQL

Скачайте инсталлятор

http://www.enterprisedb.com/products-services-training/pgdownload#windows

Рекомендуется скачать последнюю доступную версию базы данных
Запустите скачанный файл

Выполните предлагаемые поля. Обратите особое внимание на значение следующих свойств:

db user/password=postgres/123

port=5434

Откройте программу

PostgreSQL -> pgAdmin 4
В левой панели выберите узел PostgreSQL 9.6

Раскройте выбранный узел. Программа запросит пароль. Введите пароль root.

Раскройте узел

databases -> postgres
Откройте окно для выполнения SQL скриптов

Tools -> Query Tool
Последовательно открывайте sql скрипты из проекта, копируйте их содержимое в окно выполнения SQL скриптов и выполняйте их (нажав клавишу F5 или кнопку с молнией)

hibernate\resources\database.sql

После первого файла остальные нужно выполнять не в том же самом окне. А открытом уже из новой БД

hibernate\resources\schema.sql

hibernate\resources\dataFull.sql


Database Tool Window

https://www.jetbrains.com/help/idea/2016.2/database-tool-window.html

datasource описан в файлике

hibernate\resources\database.properties