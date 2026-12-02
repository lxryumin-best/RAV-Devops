---
title: "Обработка заявок: 25 минут вместо часа — куда ушли 35 минут"
date: 2026-12-02T23:55:00+03:00
draft: false
description: "Средняя обработка заявки сократилась с часа до 25–30 минут. Разбираю, куда ушли 35 минут: контекст, доступы, аудит в режиме чтения и варианты. Плюс кейс ClamAV."
tags: ["Обработка заявок", "ИИ-агенты", "Автоматизация", "IT-поддержка", "ClamAV"]
---

**Контекст (Бизнес-задача / Проблема):**
Средняя обработка заявки у меня занимает 25–30 минут, раньше уходило около часа. Это оценка по своему потоку, не бенчмарк: сокращение в среднем примерно вдвое, 45–55%. 30–35 минут ушли из головы в систему.

Час уходил не на ремонт. Сначала восстановить контекст: что за сервер, что на нём работает, чем закончилась прошлая заявка. Потом — доступы, удалённое подключение, порты или связка через частную виртуальную сеть, нюансы виртуализации.

С ростом команды хуже: чем больше контекста в головах, тем больше времени съедают записи. Это наблюдение, не измерение.

**Архитектура и Реализация (Решение):**
Агент стоит внутри закрытой виртуальной сети. Я захожу через веб-интерфейс. Он делает инвентаризацию оборудования, держит базу актуальной, до любых изменений проводит аудит в режиме чтения и приносит 2–3 варианта. Выбираю я.

Изменения фиксирует система: файлы базы агента и Git — локальный или внешний. Контекст можно прочитать, а не помнить.

## Кейс: антивирус на почтовом сервере

Dovecot и Postfix, антивирус перестал обновляться. Официальный источник обновлений из моего контура не отвечал. Я предложил VPN — не помогло.

Агент дал три варианта: зеркало напрямую к почтовому серверу, своё промежуточное зеркало, оставить без антивируса. Выбрали первый, самый быстрый. Около 3–4 минут. По моей оценке, вручную — минимум час с поиском зеркала по форумам.

## Почему у меня больше, чем в тестах

В тестах, которые я видел, сокращение было значительно меньше. У меня добавляется вторая причина: пока агент ищет варианты, я беру другую задачу. Три-четыре параллельно.

Граница жёсткая: задачи не должны пересекаться. Несколько задач на одном сервере — следить за изоляцией, технологиями и ПО, иначе всё перемешается и разбор станет дороже ручного.

{{< rawhtml >}}
<div class="custom-gallery" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 15px; margin: 2rem 0; align-items: start;">
  <a href="/posts/02122026_ticket_processing_hour_to_25_minutes/cover.png" target="_blank"><img src="/posts/02122026_ticket_processing_hour_to_25_minutes/cover.png" alt="'1 hour' struck out, '25-30 min' in orange: where 30-35 minutes of ticket handling went." style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-01.png" target="_blank"><img src="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-01.png" alt="Before: '60 min'. The hour went into context, access, VPN and ports, not into the fix itself." style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-02.png" target="_blank"><img src="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-02.png" alt="After: '25-30 min'. Agent in a closed network, inventory, read-only audit, 2-3 options, I choose." style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-03.png" target="_blank"><img src="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-03.png" alt="ClamAV case: 3-4 min vs about 1 hour by hand. Official source and VPN crossed out, mirror chosen." style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
</div>
{{< /rawhtml >}}

**Бизнес-результат (Ценность):**
За человеком остаются общая картина и направление. И выбор: быстрый вариант, который качественно меняет состояние, или полная реконструкция. Агент ищет мелкие недочёты и связанные проблемы. Когда поток упирается в потолок, я меняю архитектуру, а не скорость.

30–35 минут — это контекст, доступы, аудит и варианты. Их больше не надо держать в голове. Голова остаётся за направление.
