# Создание таблиц в базе данных
Определимся, какие таблицы нам нужны и какие связи будут между таблицами.
Основными сущностями (объектами) приложения являются цели, на которые откладываются средства и накопления (каждый факт откладывания). Соответственно, получаем 2 таблицы: Target и Accumulation.
### Колонки таблицы Target
* id - порядковый номер записи в таблице
* target - цель накопления средств
* target_amount - количество средств, необходимое для достижения цели
* target_date - дата, к которой необходимо накопить определенное количество средств
### Колонки таблицы Accumulation
* id - порядковый номер записи в таблице
* amount - накопление 
* ac_date - дата накопления
* target_id - id цели

Теперь нужно определить атрибуты колонок: тип данных, длинну, обязательность заполнения.
### Таблица Target
* id - целочисленное обязательное поле, автоинкрементируемое (SERIAL, NOT NULL)
* target - строка длиной 32 символа, обязательное поле (VARCHAR(32), NOT NULL)
* target_amount - целочисленное обязательное поле (INTEGER, NOT NULL)
* target_date - дата, обязательное (DATE, NOT NULL)
### Таблица Accumulation
* id - целочисленное обязательное поле, автоинкрементируемое (SERIAL, NOT NULL)
* amount - целочисленное обязательное поле (INTEGER, NOT NULL) 
* ac_date - дата, обязательное (DATE, NOT NULL)
* target_id - целочисленное обязательное поле (INTEGER, NOT NULL)
### Ключи и связи между таблицами
В конце определим ключи для таблиц PRIMARY_KEY (PK) и FOREIGN_KEY (FK).
Для таблицы Target PK - это колонка id. Для таблицы Accumulation PK - это колонка id.

FK у получается такой: У каждого накопления есть ссылка на цель, на которую это накопление идет. Соответственно мы должны гарантировать, что у нас не будет накоплений на несуществующую цель. Поэтому делаем ссылку от колонки target_id в таблице Accumulation на колонку id в таблице Target.

Соединяя все описания, получаем следубщие скрипты для создания таблиц:
### 1. Создание отдельной схемы
CREATE SCHEMA IF NOT EXISTS JAVA_MONEY;
### 2. Создаем таблицу Целей. Для поля id указываем то, что это PRIMARY KEY
CREATE TABLE IF NOT EXISTS JAVA_MONEY.TARGET (ID SERIAL PRIMARY KEY NOT NULL, TARGET VARCHAR(32) NOT NULL, TARGET_AMOUNT INT NOT NULL, TARGET_DATE DATE NOT NULL );
### 3. Создаем таблицу Накоплений. Для поля id указываем то, что это PRIMARY KEY
CREATE TABLE IF NOT EXISTS JAVA_MONEY.ACCUMULATION ( ID SERIAL PRIMARY KEY NOT NULL, AMOUNT INT NOT NULL, AC_DATE                 DATE NOT NULL, TARGET_ID INT NOT NULL );
### 4. Создаем внешний ключ для таблицы Накоплений
Для этого создаем запрос на изменение таблицы Accumulation (ALTER TABLE JAVA_MONEY.ACCUMULATION), указываем, что изменение будет состоять в добавлении ограничения с именем FK_TARGET (ADD CONSTRAINT FK_TARGET) и указываем в чем собственно будет состоять наше ограничение: внешний ключ для поля TARGET_ID, которое будет ссылаться на таблицу Target и ее поле ID (FOREIGN KEY (TARGET_ID) REFERENCES JAVA_MONEY.TARGET (ID)). В конце добавляем, что соответствие должно быть полным (MATCH FULL). Получаем следующий скрипт: ALTER TABLE JAVA_MONEY.ACCUMULATION ADD CONSTRAINT FK_TARGET FOREIGN KEY (TARGET_ID) REFERENCES JAVA_MONEY.TARGET (ID) MATCH FULL;

 





