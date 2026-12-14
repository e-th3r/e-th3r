## <img src="./assets/avito-mark.svg" width="24" height="24" align="absmiddle" alt="Авито">&nbsp; Авито

### Hack&Change 2026 — [AI-buddy](https://github.com/e-th3r/ai-buddy)

> Прототип на стеке Авито · **208 тестов** (89% Go / 99% TS, порог >80%) · отклик **< 1 с** · **7 MCP** · **7 SDD-спецификаций**

<table>
  <tr>
    <td width="175" valign="top"><b>Стек и поставка</b></td>
    <td>Go (<code>net/http</code>, <code>database/sql</code>), PostgreSQL / SQLite, React + TypeScript (TanStack Query, Zustand, Zod, дизайн-токены Авито), multi-stage Docker Compose</td>
  </tr>
  <tr>
    <td width="175" valign="top"><b>Ядро и MCP</b></td>
    <td>Единый слой <code>internal/services</code> для REST API, инструментов чат-агента (<code>function calling</code>, до 5 раундов, 7 инструментов) и отдельного <code>stdio</code> MCP-сервера (JSON-RPC 2.0)</td>
  </tr>
  <tr>
    <td width="175" valign="top"><b>LLM и RAG</b></td>
    <td>Подключение LLM без привязки к вендору через OpenAI-совместимый REST (YandexGPT 5 Pro, OpenAI) + детерминированный offline-мок с теми же контрактами; поиск по базе знаний на BM25 с русским стеммингом и ссылками на источники</td>
  </tr>
  <tr>
    <td width="175" valign="top"><b>Автономия и UX</b></td>
    <td>Рутинные операции выполняются сразу, критические (прод-доступы, отпуск, длинный отгул) уходят в черновик с подтверждением в один клик; права проверяет сервер, а не промпт; асинхронный <code>POST /api/chat</code> (<code>202 Accepted</code>) и телеметрия <code>GET /api/metrics</code></td>
  </tr>
</table>

### Avito ML Cup 2026 — Персональное ранжирование · [лидерборд ODS](https://ods.ai/competitions/avitotechrecsys2026/leaderboard/private)

> Соло · **73 / 843 команд** (**топ-9%**, 2030 участников, 17 сабмитов) · Private NDCG **`0.39620`** · Public **`0.39468`** (+1 на привате)

<table>
  <tr>
    <td width="175" valign="top"><b>Задача</b></td>
    <td>Персональное ранжирование рекомендательной ленты главной страницы Авито: <b>3,15 млн</b> обучающих фидов (<b>246,7 млн</b> кандидатов), до 300 объявлений в фиде, до 256 событий истории пользователя, 128-мерные <code>int8</code>-эмбеддинги, метрика full-list <b>NDCG</b></td>
  </tr>
  <tr>
    <td width="175" valign="top"><b>Свой пайплайн</b></td>
    <td>Потоковая распаковка и кеширование <code>int8</code>-эмбеддингов (PyTorch, CatBoost, Polars/NumPy), локальный NDCG-валидатор с пессимистичным tie-breaking, leak-free признаки популярности; эволюция от <b>CatBoost YetiRank</b> (<code>0.3667</code> val / <code>0.3571</code> public) и <b>MLP RankNet</b> до последовательного <b>mono-transformer</b> поверх сырой истории и кросс-семейных z-score блендов (<code>0.3709</code> val / <code>0.3615</code> public)</td>
  </tr>
  <tr>
    <td width="175" valign="top"><b>100% данных</b></td>
    <td>Адаптация и масштабирование трансформерного пайплайна (<code>avito_ranker</code> / <code>hivaze</code>): <b>10 self-supervised Trajectory Encoders</b>, 34 full-view признака (leak-free co-visitation, популярность без будущих снапшотов пользователя, контекст near-duplicates внутри фида) и 27 popularity-light признаков для устойчивости к устареванию популярности на тесте</td>
  </tr>
  <tr>
    <td width="175" valign="top"><b>Дистилляция</b></td>
    <td>6 click-label учителей (4 Transformer + 2 Bi-GRU) → knowledge distillation (<code>0.5</code> клики + <code>0.5</code> softmax учителей) с оптимизатором <b>Muon</b> в <b>12 трансформеров-студентов</b> шириной <code>d=192</code> (8 full-view + 4 popularity-light) → 5-fold × 3-seed GroupKFold (по <code>user_id</code>) дообучение на валидационных днях с 42 дополнительными признаками</td>
  </tr>
  <tr>
    <td width="175" valign="top"><b>Ансамбль и инфра</b></td>
    <td>Пер-фидовая z-нормализация, 50/50 микс train-only и fine-tuned веток и адаптивный вес popularity-light на коротких фидах (<code>&lt; 50</code> кандидатов) дали <b>val NDCG <code>0.40120</code></b> (+0.00221 к ансамблю учителей <code>0.39899</code>); 6-ступенчатый pre-submission gate (<code>has_later</code>); отказоустойчивый multi-GPU раннер <code>strict_plan_a</code> с авто-резюмом, синхронизацией артефактов и стриминговой очисткой диска на <b>2× RTX PRO 6000 96 GB</b> (Vast.ai / Colab / Kaggle)</td>
  </tr>
</table>

<p><img src="./assets/avito-bar.svg" width="100%" alt=""></p>

## 🔨 Currently building — **quake.su** tournament platform

![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=flat-square&logo=php&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-2.4-D22128?style=flat-square&logo=apache&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-auto--deploy-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Status](https://img.shields.io/badge/status-in_production-success?style=flat-square)
![Source](https://img.shields.io/badge/source-private-lightgrey?style=flat-square)

Tournament management system serving the Russian **QuakeWorld** community — live, in production, running real seasons right now.
A heavily reworked fork of the abandoned `phpTourney` engine (2004-era PHP), migrated to PHP 8.3 and extended with a full Round Robin
subsystem, multi-division seasons and an admin toolchain.

**Live instances:** [quake.su](https://quake.su) · [RQWL](https://rqwl.quake.su) · [ThunderDome](https://td.quake.su) · [Dinosaurus&Noobs](https://din.quake.su)

**What I built into it**
- ⚔️ **Round Robin engine** — Game of N / Best of N match types, configurable (and negative) point rules, frag-diff tiebreakers, live standings, AJAX possible-score calculator
- 🏆 **Seasons & divisions** — nested divisions, per-season head-admin roles, cascade clearing, season-scoped permissions
- 🗺️ **Map pool management** — per-tournament pools, clone-from-another-tournament, live preview endpoint
- 📸 **Screenshot pipeline** — upload, crop (ImageMagick with a GD fallback), cache-busted thumbnails, N-map matches
- 🛠️ **Admin tooling** — account merge, walkover handling, bracket generation, moderated news & comments, RSS feed
- 🚀 **Ops** — legacy 5.4 → 8.3 migration, `mysql_*` → `mysqli` prepared statements, GitLab CI auto-deploy to a bare-metal VPS

> 🔒 The repository is private — it holds production config and community user data.
> Happy to walk through the architecture or share code excerpts on request.
