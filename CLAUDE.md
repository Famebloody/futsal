# CLAUDE.md

Табло, пульт, заставки и справочник команд для футзала. Статический сайт без сборки: `docs/` публикует GitHub Pages. Выделен из `Famebloody/vbvfv` 2026-12-30, кода друг у друга не берут.

- `docs/index.html` — главная (ссылки), `ctl.html/.css/.js` — пульт, `overlay.html/.css/.js` — оверлей 1920×1080 для OBS, `teams.html/.css/.js` — справочник, `core.js` — `window.FUTSAL` / Node, правила и время сюда. `js/common.js` — Firebase и `?game=`. Firebase 6.1.1, namespaced API, ES5.
- Тест: `node tests/futsal.test.js`. Спецификация: `PLAN.md` (пути в нём ещё из старого репозитория).
- **Firebase общий** с vbvfv: проект `vbvfv-score`. Правила действуют на весь проект и хранятся только в репозитории vbvfv (`firestore.rules`), публикует их пользователь в консоли. На localhost страницы ходят в эмулятор `localhost:8080`.
- Матчи: коллекция `volleyball` (общая, id не должны совпадать с матчами других видов спорта), `sport: 'futsal'`. `home`/`away` `{name, short, city, color, logo, score, fouls, tos, pens: [{id, no, start}], so}`, `period` (`h1`→`brk`→`h2`→`so`→`end`), `clock {running, base, at, carry, sync, undo}`, `timeout {team, at}`, `goal {team, n, at, ts, ret}`, `show {bug, title, splash}`, `title_custom`, `cfg` (полный список — `FUTSAL.defaults()`).
- Запись: `update()` с путями через точку; поля Timestamp не записывать обычными объектами. Логотипы — только data URL, выводить через `<img>`.
- В конце тайма часы встают на длине тайма без записи в базу, `live` = false; добавленного времени нет.
- Гол в большинстве сам снимает удаление и запоминает его в `goal.ret`; «−1» возвращает его. После двух ошибочных голов подряд «−1» вернёт только последнее снятое удаление.
- Оформление: `cfg.theme` arena|light|winter, `cfg.layout` A–D, заставки `cfg.splash_bg` pitch|wood|winter (`bg-*.webp`); выбор темы winter ставит заставку winter, остальных — pitch. В winter логотипа федерации нет.
- Демо без Firestore: `overlay.html?demo=1` + `layout, theme, names, p, t, splash, bg, fouls=2,6, pen=ha, to=h, tm, hn, an, logo=0, goal=h` (`bg=1` — паркет под табло).
- Справочник: коллекция `teams_futsal`, пишет только UID из правил. Шрифты OFL: `docs/fonts/OFL.txt`.
- `cfg.logos: false` (переключатель «Логотипы» в пульте) прячет логотипы команд, поля нет — показываем (`goodLogo()` в оверлее). Сезон к турниру дописывается сам, кроме «Зимнего кубка» (`withSeason` в `ctl.js`).
