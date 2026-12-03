---
title: "ИИ забыл, на чём я остановился: сессия закрыта коммитом"
date: 2026-12-03T21:00:00+03:00
draft: false
description: "3–4 ночные сессии с ИИ, а утром пусто в голове. Правило: сессия закрыта, только если есть коммит и короткий итог. Незакрытые считает дашборд на Docker."
tags: ["ИИ-агенты", "Автоматизация", "Управление контекстом", "Git"]
---

**Контекст (Бизнес-задача / Проблема):**
За ночь у меня прошло 3–4 сессии с ИИ. К утру голова чистая: не помню, о чём вообще была речь. Нужно было вспомнить хотя бы, на чём остановился.

Контекст жил в переписке. Факт закрытия нигде не фиксировался: если сессию не закрыли, она просто висит, и непонятно, работа закончена или нет. Утро уходило на восстановление вчерашнего разговора вместо работы.

**Архитектура и Реализация (Решение):**
Правило: сессия не считается закрытой, пока нет коммита и короткого итога. Коммит делает система автоматически. Закрытие подтверждаю я: команду `/close` писать не буду, скажу о закрытии прямо в сессии.

Итог — summary без воды: что сделано и каким образом. Незакрытая сессия возвращается в работу. Возможно, её просто забыли закрыть.

Это правило фиксации, а не память. ИИ не начинает помнить лучше, но след остаётся, и его можно прочитать.

## Дашборд и сводки

Дальше нужны ежедневная и недельная сводки: возвращаться не только ко вчера, но и к неделе. В дашборде — общее число сессий, незакрытые сессии и открытые заявки Vikunja.

Vikunja остаётся архивом заявок. Списки пока разные, сессии и заявки я не смешиваю: иначе придётся разрываться между двумя площадками. Позже, скорее всего, объединю.

Дашборд — MVP на Docker, доступ только из LAN. Сначала надо понять, есть ли в нём необходимость.

{{< rawhtml >}}
<div class="custom-gallery" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 15px; margin: 2rem 0; align-items: start;">
  <a href="/posts/03122026_session_without_commit/cover.png" target="_blank"><img src="/posts/03122026_session_without_commit/cover.png" alt='Cream background. Large orange numerals "3–4" over the words "sessions a night", then a black headline: "By morning — no memory of it." A pale orange strip at the bottom reads "A session ends with a commit."' style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/03122026_session_without_commit/slide-01.png" target="_blank"><img src="/posts/03122026_session_without_commit/slide-01.png" alt='Headline "Commit is automatic. Closing is mine." A grey panel labelled SYSTEM holds the word "Commit" with the note "written for every session, no manual step". An arrow leads to an orange outlined panel labelled HUMAN holding "Closing" with the note "confirmed by me, in words, not a command". Below: "No commit — the session stays open."' style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/03122026_session_without_commit/slide-02.png" target="_blank"><img src="/posts/03122026_session_without_commit/slide-02.png" alt='A large orange "2" beside the words "answers, no filler". Two ruled rows follow: "What was done" with the note "the change itself", and "How it was done" with the note "the path that got there". The last line reads "No filler in the note."' style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/03122026_session_without_commit/slide-03.png" target="_blank"><img src="/posts/03122026_session_without_commit/slide-03.png" alt='Headline "What the dashboard counts". Three stacked counter cards: "Total sessions", "Unclosed sessions" (highlighted in orange, note "unclosed means: go back to it"), and "Open tickets · Vikunja". Under them: "Sessions and tickets stay apart for now." Footer: "MVP on Docker · LAN only · counts, not a product".' style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
</div>
{{< /rawhtml >}}

**Бизнес-результат (Ценность):**
Правило сформулировал в тот же день. На длинной дистанции не проверял: держится ли оно месяцами, пока неизвестно.

За человеком остаётся решение закрыть сессию. Коммит, счётчики и возврат незакрытых сессий берёт на себя система.

Решение, которое не записано в коммит и короткий итог, к утру не существует. Память держится системой, а не дисциплиной.
