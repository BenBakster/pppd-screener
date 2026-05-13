# PPPD Screener

Структурированный опросник для пациентов с жалобами на постоянное головокружение, шатание, ощущение неустойчивости или зрительно-провоцируемое головокружение. Сопоставление ответов с диагностическими критериями **Bárány Society (2017)** для **persistent postural-perceptual dizziness (PPPD)**.

Двуязычный: русский / українська. Переключатель в шапке.

**Open it:** https://benbakster.github.io/pppd-screener/

## Что делает

12 вопросов, покрывающих:

- **Критерий A** — хроническое течение (≥3 мес, большинство дней)
- **Критерий B** — три группы провоцирующих факторов: вертикальная поза, активное/пассивное движение, визуальные стимулы
- **Критерий C** — предшествующее событие (острый вестибулярный приступ, мигрень, паника, длительная поездка, стресс, соматическое заболевание)
- **Критерий D** — функциональное нарушение
- **Дифдиагностические флаги** — BPPV, вестибулярная мигрень, ортостатическая непереносимость, MdDS, паническое расстройство

В конце — автоматическое сопоставление ответов с критериями A–D и список флагов для исключения. Формат вывода — plaintext, готовый к копированию во врачебную запись или в мессенджер.

## Как использовать

Пациент открывает страницу, заполняет, копирует итог, отправляет лечащему врачу. Никаких аккаунтов, сервер-сайд, баз, аналитики, cookies. Всё происходит локально в браузере.

## Технически

Один файл `index.html`, чистый ванильный JS, без зависимостей. Хостится через GitHub Pages.

## Источники

- Staab JP, Eckhardt-Henn A, Horii A, et al. *Diagnostic criteria for persistent postural-perceptual dizziness (PPPD): Consensus document of the committee for the Classification of Vestibular Disorders of the Bárány Society.* J Vestib Res 2017;27(4):191–208.
- Popkirov S, Staab JP, Stone J. *Persistent postural-perceptual dizziness (PPPD): a common, characteristic and treatable cause of chronic dizziness.* Pract Neurol 2018;18(1):5–13.
- Trinidade A, Goebel JA. *Persistent postural-perceptual dizziness — a systematic review of the literature for the balance specialist.* Otol Neurotol 2018;39(10):1291–1303.
- Staab JP. *Persistent postural-perceptual dizziness.* Continuum (Minneap Minn) 2020;26(2):447–468.

## Дисклеймер

Инструмент образовательный. Соответствие критериям A–E по опроснику — повод обсудить диагноз с неврологом/отоневрологом, а не основание для самодиагностики или самостоятельного начала лечения. См. `LICENSE`.

## Лицензия

[CC BY-NC-ND 4.0](LICENSE) — Anton Vilenchyk (BenBakster), 2026.
