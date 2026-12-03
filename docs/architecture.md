# Архитектура Big Trip

[Оглавление](README.md) · [Исходная версия `643c181`](https://github.com/zarram89/htmlacademy-js-02-bigtrip/tree/643c181a0173dd17446b5b7a7d67373fe2eb76c9)

## От HTML до маршрута

[HTML](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181a0173dd17446b5b7a7d67373fe2eb76c9/public/index.html) задаёт области шапки, фильтров и списка. [Точка входа](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181a0173dd17446b5b7a7d67373fe2eb76c9/src/main.js) создаёт модели и презентеры, показывает загрузку и параллельно запрашивает события, места назначения и предложения. После загрузки данные передаются моделям, затем инициализируются три презентера. Ошибка любого запроса переводит список в состояние ошибки и отключает New Event.

| Часть | Ответственность |
| --- | --- |
| [Model](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181a0173dd17446b5b7a7d67373fe2eb76c9/src/model) | PointsModel хранит события и адаптирует snake_case API к camelCase. Модели городов и предложений индексируют справочники. Модели фильтра и сортировки хранят выбор пользователя |
| [View](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181a0173dd17446b5b7a7d67373fe2eb76c9/src/view) | Компоненты формируют HTML и передают действия через обработчики. EditPointView хранит черновик, связывает поля дат с Flatpickr и обновляет секции места назначения и предложений |
| [Presenter](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181a0173dd17446b5b7a7d67373fe2eb76c9/src/presenter) | BoardPresenter управляет списком и формой создания. PointPresenter переключает карточку и форму редактирования. FilterPresenter показывает доступные фильтры. TripInfoPresenter обновляет сводку |
| [Рендеринг](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181a0173dd17446b5b7a7d67373fe2eb76c9/src/framework/render.js) | Шаблон превращается в DOM-элемент. Служебные функции вставляют, заменяют и удаляют узлы |
| [API Service](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181a0173dd17446b5b7a7d67373fe2eb76c9/src/api/points-api-service.js) | Предметный адаптер строит запросы к трём ресурсам. Базовый ApiService добавляет заголовок авторизации, вызывает Fetch API и проверяет HTTP-статус |

```mermaid
flowchart LR
    User[Пользователь] -->|ввод и клики| View
    View -->|обработчики| Presenter
    Presenter -->|запрос изменения| Model
    Model -->|REST| API[Учебный API]
    API -->|ответ| Model
    Model -->|результат операции| Presenter
    Presenter -->|обновляет DOM| View
```

После успешного сохранения модель обновляет локальный массив. Доска синхронизирует карточки и вызывает обновление фильтров и сводки. При ошибке запроса презентер возвращает элементы управления в рабочее состояние и применяет визуальную обратную связь. Стоимость поездки суммирует базовые цены и выбранные предложения, а сортировка Price сравнивает только базовые цены. [Расчёты и сортировка](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181a0173dd17446b5b7a7d67373fe2eb76c9/src/utils.js)

## Observer в инфраструктуре и в итоговом приложении

[Observable](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181a0173dd17446b5b7a7d67373fe2eb76c9/src/framework/observable.js) хранит подписчиков в Set, поддерживает подписку, отписку и уведомление с аргументами event и payload. Он добавлен в инфраструктуру [PR №5](https://github.com/zarram89/htmlacademy-js-02-bigtrip/pull/5). В итоговой версии модели маршрута, фильтра и сортировки используют собственное состояние, а презентеры обновляются через прямые вызовы и колбэки. Observable присутствует как учебная реализация паттерна.
