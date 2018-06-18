API предназначенно для сервисов, собирающих информацию с трекеров.

Существуют следующие типы сущностей (_entity_):
+ organization
+ project
+ user
+ task

Также на данный момент поддерживаются следующие трекеры (_tracker_)
+ github
+ jira
+ mantis
+ trello


##### Получить все сущности:
    GET /storage/all

##### Получить все сущности определённого типа:
    GET /storage/{entity}/all

##### Получить все сущности трекера:
    GET /storage/{tracker}/all

##### Получить сущности определённого типа из определённого трекера:
    GET /storage/{tracker}/{entity}/all

##### Получить сущность:
    GET /storage/{tracker}/{entity}/{id}

##### Добавить новую сущность:
    POST /storage/{tracker}/{entity}

##### Обновить сущность полностью:
    PUT /storage/{tracker}/{entity}/{id}

##### Обновить только часть полей сущности:
    PATCH /storage/{tracker}/{entity}/{id}

Формат данных для добавления и обновления данных описан [тут](https://github.com/CoproCodeForces-And-Friends/KFC-project/wiki/%D0%A4%D0%BE%D1%80%D0%BC%D0%B0%D1%82-%D0%B8%D0%B7%D0%B2%D0%BB%D0%B5%D0%BA%D0%B0%D0%B5%D0%BC%D1%8B%D1%85-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)
    
