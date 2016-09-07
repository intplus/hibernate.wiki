#  Конфигурирование проекта
dammanapov edited this page 16 days ago · 51 revisions
 Pages 26

Home
Авторизация пользователя
Анализ продаж
Аналитика
Безопасность
Задача
Задача_другое
История посещений
Компания
Компания_другое
Контакт
Конфигурирование проекта
Меню
Настройки
Общие настройки
Show 11 more pages…
 Add a custom sidebar
Clone this wiki locally

	 Clone in Desktop
Скачивание проекта

Перейдите на github страничку проекта https://github.com/becomejavasenior/spring-framework

Склонируйте проект

git clone https://github.com/becomejavasenior/spring-framework.git
Установка Tomcat

Скачайте инсталлятор

Core http://tomcat.apache.org/download-70.cgi#7.0.70

Разверните архив. При желании скопируйте в удобное для вас место на диске.

Установка PostgreSQL

Скачайте инсталлятор

http://www.enterprisedb.com/products-services-training/pgdownload#windows

Рекомендуется скачать последнюю доступную версию базы данных
Запустите скачанный файл

Выполните предлагаемые поля. Обратите особое внимание на значение следующих свойств:

db password=root
port=5432
После окончания установки инсталлятор предложит установить Bundle инструментов для установленной базы данных. Для данного тренинга делать этого не обязательно.
Создание базы данных «CRM 1.0»

Откройте программу

PostgreSQL -> pgAdmin 4
В левой панели выберите узел PostgreSQL 9.6

Раскройте выбранный узел. Программа запросит пароль. Введите пароль root.

Раскройте узел

databases -> postgres
Откройте окно для выполнения SQL скриптов

Tools -> Query Tool
Последовательно открывайте sql скрипты из проекта, копируйте их содержимое в окно выполнения SQL скриптов и выполняйте их (нажав клавишу F5 или кнопку с молнией)

spring-framework\dao\src\main\resources\database.sql
spring-framework\dao\src\main\resources\schema.sql
spring-framework\dao\src\main\resources\data.sql
spring-framework\dao\src\main\resources\patch-01_2016-04-03.sql
spring-framework\dao\src\main\resources\patch-02_update_stage_deal.sql
После первого файла остальные нужно выполнять не в том же самом окне. А открытом уже из новой БД
Построение проекта

mvn clean install
в настройках струкруты проекта dao папку test пометить как папку с тестами
Запуск проекта

Способ 1

java -jar target\dependency\webapp-runner.jar controller\target\controller-1.0-SNAPSHOT.war
Способ 2

В Intellij Idea создаём Run Profile типа Local Tomcat

 Application Server Указать установленный ранее томкат сервер 

 При настройке run конфигурирации нужно перейти на вкладку "Deployment" под 
 "Deploy at the server startup" нужно  жмакнуть справа зеленый +, выбрать Artifact, 
 затем "controller:war exploded"  (Можно вроде и обычный но у меня exploded)
Ключевые endpoints

Регистрация нового пользователя http://localhost:8080/register

Войти в систему http://localhost:8080/login

Запуск и отладка проекта из IntelliJ Idea

Создайте профиль отладки

Run -> Edit Configurations
Нажмите +
Выберите опцию из списка JAR Application

Установите поля профиля
Name: crm
Path to JAR: spring-framework\target\dependency\webapp-runner.jar
Program arguments: controller\target\controller-1.0-SNAPSHOT.war
Рекомендуется для знакомства с проектом поставить breakpoints в различных методах основных классов и изучить "внутренности" программы в процессе выполнения
Запускайте проект в режиме отладки

Run -> Debug
Выберите созданный ранее профиль crm
Подключение к PostgreSQL из IntelliJ Idea

Database Tool Window

https://www.jetbrains.com/help/idea/2016.2/database-tool-window.html

Наш datasource описан в файлике

spring-framework\dao\src\main\resources\database.properties