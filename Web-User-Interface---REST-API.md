# Веб интерфейс пользователя
### сайт доступен здесь:
[rsp_web](https://mysterious-plateau-85192.herokuapp.com/)

* Для просмотра статистики необходимо авторизоваться. Логин и пароль можно получить у администратора.
* Общая статистика показывает сумму количества упоминаний личности на сайте, за весь период в базе данных. Также выводится диаграмма.
* Ежедневная статистика показывает количество страниц на сайте, где была упомянута личность, за каждый день выбранного периода.

# REST API
### Работа со справочниками.

**Для работы с API необходимо с каждым запросом отправлять параметр app_key**

app_key хранится у администратора.

Действия
* index   - получить всю коллекцию
* create  - добавить к коллекции новый экземпляр 
* show    - получить один экземпляр коллекции
* update  - обновить один экземпляр коллекции
* destroy - удалить один экземпляр коллекции

Маршруты:

Method	URL	**Action**
* GET	/api/keyword<params>	**api/keyword#index**
* GET	/api/keyword/:id<params>	**api/keyword#show**
* PUT	/api/keyword/:id<params>	**api/keyword#update**
* DELETE	/api/keyword/:id<params>	**api/keyword#destroy**
* GET	/api/site<params>	**api/site#index**
* POST	/api/site<params>	**api/site#create**
* GET	/api/site/:id<params>	**api/site#show**
* PUT	/api/site/:id<params>	**api/site#update**
* DELETE	/api/site/:id<params>	**api/site#destroy**
* POST	/api/person/:person_id/keyword<params>	**api/keyword#create**
* GET	/api/person<params>	**api/person#index**
* POST	/api/person<params>	**api/person#create**
* GET	/api/person/:id<params>	**api/person#show**
* PUT	/api/person/:id<params>	**api/person#update**
* DELETE	/api/person/:id<params>	**api/person#destroy**

### Статистика
* **Общая статистика**
Для отображения статистики нужно отправить GET запрос на url /api/general_statistics

Необходимые параметры:
* app_key # _ключ приложения_
* site_id # _идентификатор сайта_

* **Ежедневная статистика**
Для ежедневной статистики нужно отправить GET запрос на url /api/daily_statistics

Необходимые параметры:
* app_key    # _ключ приложения_
* site_id    # _идентификатор сайта_
* person_id  # _идентификатор личности_
* date_first # _начальная дата периода статистики в формате ГГГГ/ММ/ДД_
* date_last  # _конечная дата периода статистики в формате ГГГГ/ММ/ДД_
