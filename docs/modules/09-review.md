# Финальные исправления

[Оглавление](../README.md) · [Предыдущий](08-network.md)

## Задача и подход

Добавлен экран ошибки загрузки, уточнены расчёт дат, обработка удаления и редактирования. В PR появились отдельное ТЗ, критерии и журнал Cypress.

## Техническая реализация

Навыки этапа — обработка сбоя, чтение отчётов проверки. Исторический фрагмент ниже относится к снимку [`643c181`](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181/src/view/failed-load-view.js).

```javascript
import AbstractView from '../framework/view/abstract-view.js';

function createFailedLoadTemplate() {
  return '<p class="trip-events__msg">Failed to load latest route information</p>';
}

export default class FailedLoadView extends AbstractView {
  get template() {
    return createFailedLoadTemplate();
  }
}
```

## Ретроспективное обоснование

Явное состояние ошибки даёт пользователю обратную связь и предотвращает открытие формы без справочников.

## Результат и проверка

Изменения проверены по спискам файлов и diff соответствующих PR. Поведение промежуточных версий отдельно не воспроизводилось. [Проверки итоговой версии](../getting-started.md)

## История разработки

- [PR №14](https://github.com/zarram89/htmlacademy-js-02-bigtrip/pull/14/files) · `module8-test` · [HEAD PR](https://github.com/zarram89/htmlacademy-js-02-bigtrip/commit/4ed648c) · [коммит интеграции](https://github.com/zarram89/htmlacademy-js-02-bigtrip/commit/643c181)

## Оригинальные учебные задания

[Критерии проверки](../../criterias.md) · [Исторический протокол Cypress](../../cypress.md) · [Завершающее задание 8.10](https://github.com/zarram89/htmlacademy-js-02-bigtrip/blob/643c181a0173dd17446b5b7a7d67373fe2eb76c9/Readme.md#L758-L772)
