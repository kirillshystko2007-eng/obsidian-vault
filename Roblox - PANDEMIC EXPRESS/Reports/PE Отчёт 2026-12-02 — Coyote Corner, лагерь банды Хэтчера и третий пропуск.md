---
tags: [roblox, pandemic-express, report]
---
# PE Отчёт 2026-12-02 — Coyote Corner, лагерь банды Хэтчера и третий пропуск

Запрос: «вот тут сделай лагерь разбойников» (скриншот юго-западного угла острова A) + «there is gotta be quest battle pass npcs and theyre gotta be friendly». Выбор пользователя: **новый третий пропуск Outlaw** (~100 уровней, свой босс-квестодатель, скупщик, доска, ранги, награды); **враждебных бандитов в лагере нет**, все дружелюбные.
Цель: [[PE_Goals_80_Phase5_Wishes|фаза 5]]. Место **НЕ сохранено** (Edit-сессия).

## 1. Лагерь (ServerStorage.FrontierLocations.CoyoteCorner)
- `Workspace["Coyote Corner"]`, центр (-300, 22.09, 4950), зона `COYOTE CORNER` (приоритет 2). Пересобрать: `require(game.ServerStorage.FrontierLocations.CoyoteCorner:Clone()).build()`.
- Частокол с тремя входами: ворота к городу («TURN BACK» снаружи / «HATCHER'S» внутри, черепа), пролом на востоке (опрокинутый фургон), тропа по обрыву мимо вышки.
- Внутри: костёр с вертелом и лавками, 7 палаток, палатка босса над обрывом (карта «RAIL LINE», сейф «ARGENT RAIL CO.» с золотом, пирамида ружей), украденный крытый фургон с добычей с поезда, вышка, загон, дерево с петлёй, доска «WANTED THE SHERIFF», бельевая верёвка, кухня, ящик динамита, нужник на краю, 8 фонарей. 1376 деталей.
- Старый декор пустыни со двора перенесён в `ServerStorage._MapBackup["CoyoteCorner_pre_build_2026-12-02"]`.
- Подвох: у SurfaceGui `MaxDistance = 250` надписи пропадали в Edit — у всех вывесок лагеря теперь `MaxDistance = 0`.

## 2. Дружелюбные NPC (L.buildFolk)
| NPC | Где | Что делает |
|---|---|---|
| `Workspace.GangBoss` — **Jeb Hatcher** | у входа в палатку босса | квестодатель пропуска Outlaw (подсказка Talk) |
| `Workspace.GangFence` — **Mole** | у украденного фургона | скупщик ценностей, 80 % (ValuableCatalog.FENCES) |
| 3 бандита в `Coyote Corner.Folk` | у ящика с картами, у загона, на вышке | массовка с idle |
- Сделаны из `MonsterTemplates.Bandit` **без** Brain / HitBox / тегов Enemy, Hostile / награды; одежда из `BanditOutfits`; HumanoidRootPart закреплён; атрибут `Friendly`.
- Скрипт `FriendlyGuard` в каждом: смерть отключена, здоровье сразу возвращается.
- Доска заданий `Workspace.HatcherBoard`: BoardBack с тегом и атрибутом `QuestBoard = "Outlaw"`, смотрит на костёр, навес и нож в раме.

## 3. Пропуск Outlaw — «Hatcher Gang» (ключ данных `O`)
- **ProgressionCatalog**: трек `Outlaw` (giver Jeb Hatcher, passPlaces GangBoss, passZone COYOTE CORNER).
  - Ранги: Greenhorn (1) › Road Agent (26) › Desperado (51) › Kingpin (76). Цвет зелёный.
  - Награды за уровни: деньги, виски, нож, двустволка, Винчестер, бинты, перки `Perk_GangTrust` («Hatcher's Nod» 10 % и «Family» 20 %) и «Busy Hands».
  - Особые награды: жетоны культа на 10/40/70; титулы Road Agent / Desperado / Train Robber / King of Coyote Corner; **2 новых револьвера** «Blackjack» на 30 (воронёная сталь + латунь) и «Red Eye» на 80 (чёрное железо, красная рукоять). Эмоций у банды пока нет.
  - `C.TrackOrder` теперь = Guild, Sheriff, Outlaw; перенос наград на 100 уровней идёт по TrackOrder; новая `C.trustPerk(trackId)`.
- **12 заданий** (o_*):
  - разведать станцию и гильдию; 4 тайника;
  - 4 бандита Calloway на Outlaw's Roost; 6 зомби + 2 тайника в Gravesend;
  - 6 бандитов Fort Cinder; 5 мест Dead Frontier;
  - **The Blood Scratch**; 4 тайника Widow's Mine; 10 монстров ночью;
  - **The Doomslinger**; бандиты + тайники Devil's Refinery; **The Ranked**.
- **ProgressionService**:
  - `GIVERS.Outlaw = "GangBoss"`; ключ `O` в blank / sanitize;
  - реплики Джеба (approve / deny / lucky / paid / idle / full / wrong / wait);
  - отдельные «чужая бумага» реплики: гильдия про бумагу Хэтчера, Шериф про бумагу Хэтчера, Джеб про ордер Шерифа;
  - перк доверия через `Catalog.trustPerk`.
- **ProgressionClient**: 3 вкладки (GUILD / SHERIFF / GANG) сдвинуты влево от кнопки X; герб «H»; подпись пропуска; «Gang's cut»; подсказка в трекере.
- **ArmoryCatalog.RewardSkins** + `ServerStorage.RevolverSkins`: Blackjack, RedEye (из Joey, звук Joey).

![[2026-12-02_outlaw_ledger.jpg]]

## Проверено (Play, 1 клиент, звук выключен)
- Подсказки: `Talk / Jeb Hatcher` и `Sell valuables / MOLE, THE GANG'S FENCE · 80%`.
- Доска Outlaw: 6 листовок (o_case, o_fingers, o_calloway + 3 случайных).
- Цепочка задания «Light Fingers»: взять листовку → показать Джебу → approved → 4 тайника (debug) → сдать → paid, +90 standing, +$70.
- Награды: L20 титул Road Agent (UnlockedTitles), L30 Blackjack (посылка на телеграф, ParcelCount 1), L21 перк `Perk_GangTrust = 0.1`. Получение в городе отказано (пропуск только в лагере).
- Урон: 500 урона Джебу → 100/100. Idle-анимации играют (ContrabandistIdle / MerchantIdle).
- Журнал [J] у лагеря открывается на вкладке HATCHER GANG (скриншот выше). Ошибок скриптов в консоли нет.
- Расстановка (лучами): ноги всех NPC на земле / полу вышки, ни с чем не пересекаются; перед доской свободно.

## НЕ проверено
- **Как выглядят NPC и доска в 3D**: рендер сцены Studio упал (чёрный кадр в Edit и Play, интерфейс рисуется). Нужен перезапуск Studio и снимки.
- Как выглядят новые револьверы; листовки банды на доске вблизи; два игрока; реплики Джеба на экране.
- Задания на убийства в Dead Frontier проверены только кодом (тот же механизм, что у гильдии и шерифа).

## Откат
`ServerStorage._AnimBackup`: `ProgressionCatalog_pre_outlawpass_2026-12-02`, `ProgressionService_pre_outlawpass_2026-12-02`, `ProgressionClient_pre_outlawpass_2026-12-02`, `ArmoryCatalog_pre_outlawpass_2026-12-02`, `ValuableCatalog_pre_outlawpass_2026-12-02`, `CoyoteCorner_pre_outlawpass_2026-12-02`. BanditDirector не изменён.
