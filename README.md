# Hot Cherry Observatory

## О проекте / токене

🍒 CHERRY is your first sticker buddy on the Telegram journey.

Самоописание из метаданных токена; заявления проекта не проверены независимо.

Источники (проверены 2026-11-27):

- <https://tonapi.io/v2/jettons/EQBKRSNRkeP1-2jcg5T_f__0s5Hj-vrbfNLMQy8dnZs7xd_p>

Generated from https://github.com/Freebielife/TON-Observatory-Template.

Run python3 -m scripts.refresh_observatory; python3 build.py; python3 verify.py.
Publish index.html in TON Sites only after independent on-chain verification.
Snapshot and on-chain sections refreshed and verified on 2026-11-27. No future refresh schedule has been verified.
Only native TON swap pairs supported. Locks, staking and custom project NFT badges are configured through project.json and verified against TonAPI.
Configure your GitHub workflow scheduler before launch.

Foundation version: 1.3.0. Holders show 10, expandable to top 20.
`project.json` is the per-project specification. Contract/pool/precision changes require regenerating from the factory; do not reuse another token's snapshot.
Run `python3 build.py` for an atomic bundle and `build/report.json` size report.
No external fonts, scripts or images are needed to render the saved page. The refresh button reads `data/snapshot.json` from Freebielife/CHERRY on GitHub, with the embedded snapshot retained if fetching fails.


## Сверка официальных ссылок

Проверено 2026-11-27. Официальный сайт <https://hotcherry.online/> показывает заданный мастер-адрес `EQBKRSNRkeP1-2jcg5T_f-vrbfNLMQy8dnZs7xd_p` и ведёт на Telegram-канал <https://t.me/HotCherryTG>; эти ссылки включены в интерфейс. Отдельный старый канал <https://t.me/hotcherryton> публикует другой мастер-адрес (`EQDwEJ57L-L70XfiFo7YY_uaam8vMdQEgftxrWeD2Ite1UnX`) и не используется.

Проектный репозиторий: `Freebielife/CHERRY`. Исходный шаблон: `Freebielife/TON-Observatory-Template`. Корневой `index.html` предназначен для публикации через Resistance Tools / TON Storage. Проверка планового запуска производится отдельно.

Встроенный логотип баннера и эмблема разделов используют предоставленное изображение; они не загружаются снаружи.
