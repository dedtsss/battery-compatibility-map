# Battery Compatibility Map — agent rules

## Обязательный язык публикаций GitHub

Новый авторский человекочитаемый текст GitHub — по-русски (задачи, PR, комментарии, отчёты, коммиты и документация); технические идентификаторы, команды, машинные форматы и необходимые цитаты не переводить. Исключения — по явному указанию владельца или технической необходимости. Не переписывать историю массово. [Единая политика](https://github.com/dedtsss/agent-dispatch/blob/main/docs/memory/github-russian-language-policy.md).

This is the canonical rule file. Read the task/Issue, this file, and only relevant files.

- Make the smallest correct change on a focused branch; preserve unrelated work and avoid speculative features or broad refactors.
- Treat `data/relations.csv` as user-reported practical evidence, not manufacturer fact. Do not invent compatibility, adapter behaviour, electrical safety, or protection details.
- Keep uncertainty and warnings about connector shape, polarity, contacts, thermistor/ID pins, current capability, over-discharge, and overheating protection unless evidence justifies changing them.
- Prefer surgical data changes and keep the site static unless the task explicitly requires otherwise.
- Do not expose or commit secrets or private data; do not merge or change deployment without explicit authorization.

Inspect changed pages/tables in a browser when practical. If no automated test applies, say so and report exact manual validation and remaining risks.
