---
name: harness
description: "Показать устройство Work-харнесса: все команды, скиллы папки Work, описание foreman, review/QA-loop и полный Markdown-документ HARNESS.md."
---

# Команда /harness

Пользователь запросил описание нашего харнесса.

1. Прочитай `HARNESS.md` рядом с этим `SKILL.md`; если файла нет — `/home/user/Work/.harness/HARNESS.md`.
2. Выведи его содержимое в ответе **целиком как Markdown** (не пересказывай и не сокращай разделы про foreman и скиллы Work). Если файл недоступен — перечисли содержимое `/home/user/Work/.harness/` и `/home/user/Work/bb-plugin-work-harness/skills/` и опиши харнесс по этим файлам.
3. При необходимости проверь актуальный список скиллов:
   - `/home/user/Work/bb-plugin-work-harness/skills/*/SKILL.md`
   - `/home/user/.bb/skills/*/SKILL.md`
   и допиши в ответ отсутствующие команды, не удаляя данные из HARNESS.md.
4. Не запускай другие режимы (прораба, review-loop, learn и т.п.) автоматически — это только справка.
