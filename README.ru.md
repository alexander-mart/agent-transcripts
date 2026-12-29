# agent-transcripts

[English](README.md) | [Русский](README.ru.md)

Набор CLI-скриптов для быстрого экспорта сессий локальных AI-агентов (`pi`, `pi` субагенты и `bb-ide`) в компактный JSON для анализа в веб-чатах (Gemini / AI Studio).

## Зачем это нужно
- **Формат для веб-чатов:** переводит `.jsonl` / `.jsonl.zst` в валидный `.json` в одну строку (`jq -sc '.'`), убирая лишние пробелы и переносы строк без потери данных.
- **Без мусора в `$HOME`:** складывает экспорты в `~/.cache/transcripts` (переопределяется через `TRANSCRIPT_OUT_DIR`).
- **Готово к вставке:** автоматически копирует путь к созданному файлу в буфер обмена X11 (`xclip`) и выводит его в терминал.

## Команды
Аргумент `N` (по умолчанию `1`) работает по принципу `HEAD~N`: `1` — текущая/последняя сессия, `2` — предпоследняя и т.д.

- `pi-last [N]` — экспорт сессии из терминального **Pi Agent** (`~/.pi/agent/sessions`).
- `pi-sub-last [N]` — экспорт сессии субагента **Pi** (`~/.pi/agent/subagent-sessions`).
- `bb-last [N]` — экспорт треда из **bb-ide** (`bb thread list` -> сортировка по `updated_at` -> `bb thread export`).

## Конфигурация (переменные окружения)
- `TRANSCRIPT_OUT_DIR` — директория сохранения (по умолчанию `~/.cache/transcripts`).
- `PI_CODING_AGENT_SESSION_DIR` — путь к сессиям Pi (по умолчанию `~/.pi/agent/sessions`).
- `PI_SUBAGENT_SESSION_DIR` — путь к сессиям субагентов Pi (по умолчанию `~/.pi/agent/subagent-sessions`).

## Зависимости
`bash`, `jq`, `zstd`, `bb`, `xclip` (опционально, для автокопирования пути).

## Установка
```bash
mkdir -p ~/.local/bin
cp pi-last pi-sub-last bb-last ~/.local/bin/
chmod +x ~/.local/bin/{pi-last,pi-sub-last,bb-last}
```
