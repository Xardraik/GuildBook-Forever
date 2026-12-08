# GuildBook Forever — Гильдейская Книга

Guild management and raid loot addon for WoW Forever 1.60.1 (Interface 16001).
Актуальная публичная сборка: **1.0.4 RC12** (предварительная версия, build 20261208-RC12).

[Download ZIP / Скачать](https://github.com/Xardraik/GuildBook-Forever/releases/download/v1.0.4-rc12/GuildBookForever-1.0.4-rc12-public.zip) · [Release notes / Изменения](https://github.com/Xardraik/GuildBook-Forever/releases/tag/v1.0.4-rc12) · [Issues / Ошибки](https://github.com/Xardraik/GuildBook-Forever/issues)

## 1.0.4 RC12
- Birthday day/month editor moved directly into the member profile. The separate birthday page is removed.
- Time zone selector supports wheel scrolling, a vertical scrollbar and Russian city examples for all 11 Russian time zones.
- Removed Home summary/notifications tabs, the global notifications button and the Membership, Attendance and Synchronization tabs in Guild Development. Existing data, personal sync history, raid journal attendance and trial reminders remain.
- 262 syntax/regression checks passed across both editions. Targeted UI simulation checks passed; visual acceptance in the actual game remains pending.

## Русский
- День рождения редактируется прямо в профиле участника, между часовым поясом и заметками гильдии.
- Часовые пояса: прокрутка мышью и полоса прокрутки, города для всех 11 зон России.
- Убраны вкладки сводки и уведомлений, общая кнопка уведомлений, вкладки динамики состава, посещаемости и синхронизации в развитии гильдии. Накопленные данные не удаляются.
- 262 проверки синтаксиса и регрессии пройдены, целевые проверки интерфейса в имитаторе пройдены; визуальная проверка в игре ещё не проведена.
- WoW Forever 1.60.1, Interface 16001, build 20261208-RC12.
- Только публичная редакция. Не устанавливать поверх индивидуальной закрытой сборки владельца.

## 1.0.4 RC11 — UI hotfix
- Fixed overlapping holiday appearance settings and loot controls. All four holiday modes and the direct toggle remain available.
- 262 syntax/regression checks passed across both editions; additional holiday animation, mode and layout checks passed. In-game visual acceptance pending.
- WoW Forever 1.60.1, Interface 16001, build 20261208-RC12.

## Исправление интерфейса
- Панель праздничного оформления перенесена в свободную правую нижнюю область настроек добычи. Сохранены все четыре режима и кнопка включения/выключения.
- 262 проверки синтаксиса и регрессии пройдены, дополнительные проверки анимации, режимов и расположения элементов пройдены. Визуальная приёмка в игре ещё не проведена.
- Публичная редакция. Не устанавливать поверх индивидуальной закрытой сборки владельца. Закройте игру и сохраните резервную копию аддона и SavedVariables.

## English — 1.0.4 RC10 (preview)
- On-demand management report, raid attendance trends, synchronization coverage in member profiles and pinned notes.
- Optional birthdays and guild dates, raid reserve matching, private probation dates, poll participation and notification center.
- Optional holiday decorations, member time zones, membership trends and additional transport fixes.
- WoW Forever 1.60.1, Interface 16001. Build 20261208-RC10.
- 386 automated checks passed across public/private editions and additional scenarios. Real two-client delivery, visual acceptance and in-game performance are still pending.

## Русский — 1.0.4 RC10 (предварительная версия)
- Временный отчёт руководства, посещаемость, актуальность данных в карточках, закрепление заметок.
- Добровольные дни рождения, памятные даты, подбор резерва, испытательные сроки, расширенные опросы и центр уведомлений.
- Новогоднее оформление, часовые пояса, динамика состава и исправления транспорта.
- 386 автоматических проверок пройдено по отчёту сборки. Игровая приёмка, обмен между двумя клиентами и производительность ещё не подтверждены.
- Только публичная редакция. Не устанавливать поверх индивидуальной закрытой сборки владельца.
- Перед заменой закройте игру, сохраните копию аддона и SavedVariables вне AddOns. Не удаляйте WTF. В архиве папка GuildBookForever.

## Возможности

- Реестр гильдии, карточки персонажей: экипировка, таланты, роли, звания, заметки, активность и прогресс; история бывших участников по GUID.
- Рейдовые составы, календарь и заявки, подтверждение участия, объявления, опросы и поиск группы.
- Master Loot и Roll: окно заявок, сравнение экипировки, таймер, очередь предметов, серия +1 и разовые поправки к броскам. Выбор используемых систем добычи.
- История рейдов и добычи, сопоставимая аналитика DPS/HPS/DTPS, наблюдаемая посещаемость, сравнение по условиям боя с указанием источника и полноты.
- Профессии и рецепты, доступные снимки банков, снабжение и виртуальный учёт ресурсов.
- Справочник предметов, комплектов и чар; отдельный слой наблюдаемой добычи Everloot: 2171 подтверждённая связь по 908 ID предметов на 01.12.2026. Поиск по имени, ID и источнику; названия считываются из игрового клиента, известные русские и английские варианты сохраняются.
- Встроенное руководство: «Справочник → Справка», 29 тематических глав, русский поиск и фильтры по ролям. Диагностика: /gb diag, /gb luacheck, /gb perf, /gb syncstatus, /gb transport.

Обмен доступными информационными данными происходит внутри игры с учётом разрешений, без обязательной регистрации или внешнего сервера. Неизвестные данные не выдаются за нулевые значения. Аддон не управляет боем, не назначает игровые звания, не создаёт предметы и не выдаёт добычу без действий игрока. Рекрутинг отключён.

## Installation / Установка

Close the game, back up your addon folder and SavedVariables outside AddOns, then extract the GuildBookForever folder into the game's Interface/AddOns directory. Do not remove WTF. Do not install the public edition over the individual private owner build. Keep only one active copy of the addon.

Закройте игру, сохраните копию папки аддона и SavedVariables вне AddOns, затем распакуйте GuildBookForever в Interface/AddOns. Не удаляйте WTF. Не устанавливайте публичную версию поверх индивидуальной закрытой сборки владельца. Не оставляйте одновременно старые и новые копии. Открытие: /gb или значок у миникарты.

## Status / Статус

Release candidate, not a fully accepted stable release. Full live acceptance, two-client synchronization and FPS checks are pending. The public edition does not contain private owner configuration or the private database.

## Источники данных

Data from Everloot (https://everloot.app), CC BY-SA 4.0: https://creativecommons.org/licenses/by-sa/4.0/. Отдельный наблюдаемый слой от 01.12.2026 отфильтрован до публичных подтверждённых записей; преобразован к числовым ID и счётчикам. Условия относятся к этому слою, а не ко всему коду. См. OBSERVED-DATA-LICENCE-RU.txt. Стартовые справочные записи имеют собственные указания происхождения; полный частный справочный экспорт не включён.

Интеграция с Оружейной отсутствует: данные персонажей поступают только из доступных игровых источников и обмена аддоном.

