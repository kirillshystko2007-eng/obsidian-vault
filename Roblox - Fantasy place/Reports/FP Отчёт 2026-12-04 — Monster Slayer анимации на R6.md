---
tags: [fantasy-place, reports, animation]
date: 2026-12-04
---
# FP Отчёт 2026-12-04 — Monster Slayer анимации на R6

Назад: [[FP Отчёты — журнал]]

**Задача (пользователь):** пак `Monster Slayer Animation Pack R6 - BuiltByBit.zip` (Downloads) перенести на R6-манекен в плейсе.

## Что сделано
- Пак: BuiltByBit resource 112910 v2.0, лицензия BuiltByBit EULA. RBXM: 130 KeyframeSequence = 100 уникальных клипов + 30 превью-копий на риге пака (выброшены).
- Проверка на вредоносный код: 2 скрипта — `.README` (только комментарий) и `Animate` (стандартный R6 Animate, без require/loadstring/HttpService). Оба НЕ перенесены; в плейсе от пака 0 скриптов.
- `Workspace.R6` (уже был в плейсе) получил меч пака: `Hilt` (MeshPart) + `Hilt.Blade`, Motor6D `Hilt` Right Arm→Hilt (C0/C1 как в паке), Massless, без коллизий.
- `ServerStorage.RBX_ANIMSAVES.R6` (ObjectValue → Workspace.R6) — все 100 клипов: Animation Editor → выбрать R6 → Load. Атрибуты `PackCategory` (Gun, ClawSkills, Aerial, Hex, Leech, Greatweapon/…, Dashes, Stuns, Emotes, Root) и `Source`. Дубль имени → `Double Cleaving Strike 2`.
- `ServerStorage.MonsterSlayerPack_R6`: `ClipIndex` (категория | клип), `RA_ProvenanceManifest`, `PackPreviewRig_Greatweapon` (риг пака без скриптов — эталон меча).

## Кости вне R6
Двигается только `Hilt` (34 клипа с мечом). `Hilt2`, `Pistol Grip`, `gun head`, `Handle`, `BoneDaggerHandle` (Ground Spike Cast), `SkateboardWeld`, `RightHand` — пропов в паке нет, клипы играют без них.

## Проверено (observed)
- Groundbreaking Strike на 1.55 с проигран на манекене в Edit (KeyframeSequenceProvider, временный id) — меч в руке, поза верная.
- Манекен возвращён точно в исходную позу/позицию.

![[img/2026-12-04_monster-slayer-groundbreaking.jpg]]
![[img/2026-12-04_monster-slayer-rest.jpg]]

## Не сделано / TBD
- Клипы НЕ опубликованы — id анимаций нет; для игры нужна публикация (от аккаунта/группы владельца игры).
- Парные клипы (Attacker/Target) требуют второго манекена — не добавлен.
- Плейс НЕ сохранён.

## Урок (Edit-mode)
После превью через Animator:StepAnimations в Edit поза «залипает» в Motor6D: сброс Transform и CFrame не помогают (при включении моторов поза возвращается). Рабочий сброс: временный Animator + 1-кадровый KeyframeSequence с identity-позами → StepAnimations → Stop/Destroy.

## Исправление (тот же день)
Пользователь не видел клипы в Load. Причина: Animation Editor связывает риг с сейвами через `R6.AnimSaves` (ObjectValue на риге → `RBX_ANIMSAVES.<папка>`); без него он создал свою пустую `RBX_ANIMSAVES.R6`. Клипы перенесены в неё, моя папка удалена. **Правило:** при импорте сейвов сначала открыть редактор на риге (или самому создать `rig.AnimSaves` с Value = папка в RBX_ANIMSAVES).

## Движение игрока (тот же день, запрос пользователя «WASD»)
- Аватар игры переключён пользователем на **R6** (Avatar Settings; первая попытка не сработала — тест спавнил R15).
- Опубликованы (userId 2720869377, Approved): **MS_BlastIdle 138187720280871**, **MS_BlastWalk 100693116868295**, **MS_BlastRun 115476050298389**. Файлы .rbxm: `Documents/HallaTerra/RobloxExport/anims/`. Пайплайн: SerializeInstancesAsync → hex → локальный node-мост 127.0.0.1:8765 (в allowlist MCP добавлен **с портом**) → open_cloud_invoke assetType Animation.
- `StarterPlayer.StarterCharacterScripts.Animate` — форк стандартного R6 Animate: idle/walk/run из пака, выбор walk/run по скорости (гистерезис 6/8 st/s), скорость клипа = скорость / эталон (атрибуты WalkRefSpeed 3.2, RunRefSpeed 11, WalkToRunSpeed 8, RunToWalkSpeed 6). Jump/fall/climb/sit/tool/эмоции — стандартные R6.
- Замер шага: Walk ≈ 3 st/s (медленный боевой шаг), Run ≈ 9–12 st/s; при WalkSpeed 16 бег идёт ×1.45.
- **Проверено в Play (1 клиент):** покой → Idle; W/A/S/D → Run ×1.45 на 16 st/s; стоп → Idle; ошибок нет. Плавность на глаз не оценена (только кадр).
- Плейс НЕ сохранён.

![[img/2026-12-04_player-run.jpg]]
