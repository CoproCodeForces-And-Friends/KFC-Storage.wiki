API storage-service'а, которое он предоставляет сервисам, которые будут запрашивать и агрегировать данные.


##### Получить словарь организаций:
     GET storage/organization/dictionary

##### Получить задачи по фильтру:
     POST storage/task/search/

Фильтр - JSON с полями:

* namePattern: string // совпадение по подстроке в имени
* trackers: []        // массив id. TODO 
* oraginzations: []   // массив id 
* projects: []        // массив id
* members: []         // массив id. TODO