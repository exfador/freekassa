![FreeKassa · Python](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-freekassa.png)

# Платёжные ссылки и статусы FreeKassa

В [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-app-py-f579.svg" alt="app.py" align="absmiddle">](app.py) собран пример на Python с библиотекой `requests`. Начните с функции `main()`, чтобы увидеть, как связаны настройки магазина, создание заказа и проверка его состояния.

## Два способа начать

**Нужна ссылка для покупателя.** Смотрите `make_sci_link`. Функция собирает ссылку по параметрам платежа.

**Нужен статус заказа.** Смотрите `create_order` и `get_order_status`. Для периодической проверки в примере есть `OrderPoller`.

> [!CAUTION]
> Запуск с рабочими параметрами магазина может создать реальный заказ. Для изучения примера достаточно прочитать код.

## Что изучить в коде

| Задача | Реализация |
| --- | --- |
| Задать параметры магазина | `FreeKassaConfig` |
| Сформировать ссылку | `make_sci_link` |
| Создать заказ | `create_order` |
| Запросить статус по ID | `get_order_status` |
| Периодически проверять статус | `OrderPoller` |
