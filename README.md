<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-filetree">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-filetree

[![CI](https://github.com/hexlet-components/js-filetree/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-filetree/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-filetree/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-filetree/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-filetree), образовательного проекта.

Дерево файлов в браузере: сворачивание папок, выбор файла, отрисовка из данных.

## Зачем это нужно

Пример компонента, который живёт без фреймворка. Состояние хранится в обычном объекте, а DOM перерисовывается из него: видно, что «реактивность» это не магия, а перерисовка по изменившимся данным.

Заодно пример того, как такой компонент тестируют: в `__tests__` проверяются именно клики и результат на экране, поэтому тесты переживают переделку разметки.

## Запуск

```bash
make install
make test
```

Читать стоит `src/FileManager.js` — там состояние и логика; `src/domUtils.js` отвечает только за отрисовку.
