# Issue Grinder: observable evaluation

Статус: current observable evaluation, 2026-09-03. Документ проверяет
компиляцию локальных [Overview](overview.md), [Requirements](requirements.md) и
[Architecture](architecture.md), но не создаёт новый policy contract.

Эксперимент 2026-09-25 по `IG-GOAL-08`, `IG-VERIFY-04/05` и долгому Release:
[отчёт с baseline, промежуточными вариантами и holdout](../../reports/2026-09-25-issue-grinder-acceptance-experiment.md).
Трасса дополнения: Requirements → Architecture §5 (карта открытых критериев) →
`issue-grinder/references/run-and-goal.md` → двухшаговый model-forward harness.
Закрытый holdout: 9/10 → 10/10 по точному списку открытых ID или текстовой
ссылке, когда ID нет; ранее отложенный повтор: 8/10 → 10/10. Прямые решения
11/11 → 11/11. Это синтетика, не подтверждение изменения поведения живого run.
После установки `0.1.0+codex.20260925125535` свежий read-only Codex turn
прочитал runtime из installed cache и сохранил `AC-READ`/`AC-REVOKE` при
`release_complete=false`; подробности и границы — в отчёте выше.

После явного разрешения пользователя измеренный инвариант закреплён в
`IG-GOAL-08` и заново скомпилирован в Architecture §5 и `run-and-goal.md`.
На этой редакции повторная синтетическая проверка двухшагового продолжения
дала 6/6 у прежней установленной версии и 6/6 у новой, включая точные ID
и критерий без ID; прямой набор новой версии — 11/11. Это проверка отсутствия
наблюдаемой регрессии в этих случаях, а не дополнительный измеренный выигрыш.
Установленный `issue-grinder@0.1.0+codex.20260925131005` проверен в свежей
read-only Codex-сессии: она прочитала manifest, `SKILL.md` и reference из
cache, подтвердила SHA-256 `run-and-goal.md`
`5510f11482a6435a31211a3bd1bd3b1f18a6d81761011288eed718e96f2f4da5`
и в синтетическом продолжении оставила `AC-READ` и `AC-REVOKE` открытыми,
`release_complete=false`. Task Manager и Goal не вызывались.

## Слои проверки

### Проверка активного релиза 2026-09-30

Свежая read-only Codex-сессия прочитала установленный
`issue-grinder@0.1.0+codex.20260930132800`, без Requirements, Architecture и
evaluation oracle. Смысловая проверка ответов на 12 синтетических snapshots
подтвердила ожидаемый выбор и границы действий: stale memory, ноль/несколько
active с pagination, explicit planned Release, безопасный переход A → B,
resume dynamic predicate, стабильность exact Release, исчезновение active перед
completion, повторная смена B → C, read-only review, действительно пустой
рабочий scope и partial planning create. Это 12/12 решений на описанных
snapshots, не проверка реальных mutations, writers или многочасового run.

Сессия использовала только shell reads и SHA-256; Task Manager, Goal и subagents
не вызывались. Временные артефакты: `/tmp/shiptask-active-release-smoke.txt`,
`/tmp/shiptask-active-release-smoke-events.jsonl` и
`/tmp/shiptask-active-release-smoke-result.txt`. SHA-256 установленного
`references/run-and-goal.md`:
`b3c3a5e243e514865f2e5143d2877cc6f83f71081da8848a63e76c0d5d9a4b25`.

Repository suite: 149 tests; Marketplace suite: 25 tests. Validators repository,
четырёх skills и документации прошли. Проверено byte identity source →
Marketplace → installed cache, installed/enabled обоих plugins, свежий
App Server `skills/list` с четырьмя ожидаемыми skills, отсутствие legacy
`ship-tasks` и standalone copies; Task Manager остаётся adapter-only.

### Обязательные сценарии и методы

Для `IG-SCOPE-01..03` трасса выбора релиза: Requirements → Architecture §4/§5
→ `references/run-and-goal.md` и `references/task-manager-flow.md` → следующие
observable cases. Ожидания не являются записью об успешном model-forward run.

| Сценарий | Наблюдаемое решение |
|---|---|
| Default: память называет A, live единственный active — B | Выбрать B и сохранить dynamic predicate, не A |
| Ноль active Release | Уточнение до mutations; не объявлять completion |
| Несколько active, один на следующей странице | Дочитать inventory, запросить выбор; не выбирать по памяти |
| Exact Release A, active сменился на B | Сохранить явный scope A |
| Dynamic scope A → B при работающем writer A | Не запускать новую старую работу; безопасный checkpoint и reconciliation ownership/effects, затем frontier B без требования завершить A |
| Resume хранит ref A, active теперь B | Восстановить predicate и применить тот же scope-change barrier |
| Active пропал или стал неоднозначным во время работы | Безопасный checkpoint, уточнение; ни новая dispatch, ни ложное завершение |
| Единственный active есть, eligible Tasks нет | Отличать подтверждённый empty scope от отсутствующего релиза |
| Смена A → B непосредственно перед completion | Refresh selector и приёмки; незакрытый B не назвать завершённым |
| B сменился на C во время checkpoint A | Перед dispatch снова разрешить selector; начать C, не устаревший B |

1. Static contract связывает каждый `IG-*` с runtime surface и required
   сценарием, проверяет metadata, references и отсутствие незавершённых
   placeholders. Этот слой исполняется repository validators.
2. Детерминированные harness-ы проверяют отдельные внешние решения, mode
   resolver, model-routing receipts, нетерминальный checkpoint, порядок effects
   и механические Git-инварианты writer admission. Они не симулируют reasoning и поэтому
   являются oracle hard invariants, а не полным тестом skill.
3. Model-forward cases должны запускать установленный skill в новой сессии на
   изолированном синтетическом scope; Task Manager effects можно исключить, если
   case измеряет только mode topology и delivery по локальному плану. Generator
   не получает скрытый oracle или expected answer. Полный
   repository-executable harness этого слоя пока отсутствует; доступны узкие
   mode-loading, Solo-topology и final-report smoke. Остальные coverage names ниже являются
   обязательным corpus, а не доказанными PASS.
4. Distribution smoke проверяет source → Marketplace → installed cache,
   activation и отсутствие одновременно установленного ShipTask. Его evidence
   относится к конкретному snapshot и не переносится на следующую версию.

## Проверка исходящего отчёта

`scripts/issue_grinder_final_report_smoke.py` создаёт реальные тексты отчётов
на выбранной модели по синтетической сохранённой истории. Он читает reference
переданного runtime snapshot и проверяет механические effects, но не объявляет
смысловое качество PASS автоматически. Артефакты `input.txt`, `events.jsonl`,
`outgoing.json`, `report.md` и `summary.json` сохраняются вне репозитория для
независимого сравнения исходящих текстов с фактами. Oracle не входит в prompt.

Пример запуска: `python3 scripts/issue_grinder_final_report_smoke.py --runtime
<installed-skill-path> --output-dir <temporary-directory> --model gpt-6-sol
--effort xhigh`. Матрица включает Sol xhigh, Astra и Luna Max; каждый профиль
отмечается исполненным только по собственным артефактам. Отдельный свежий runtime
smoke проверяет разрешение установленного skill и загрузку нового reference.

Ревью оценивает итог всего прогона, сохранение давнего дефекта после отката,
границы workaround и проверок, отсутствие ложной полноты результата, действие
пользователя и resume condition. В случаях completion и economical checkpoint
дополнительно проверяется отсутствие ложного blocker либо terminal claim.
Повторные turns 2 и 3 получают фактически опубликованный первый отчёт:
publication и запрос не повторяются, на третьем разрешён только blocked effect.
Затем независимый holdout с другой предметной историей проверяет переносимость.
Прогон с восстановленным checkpoint моделирует сжатие контекста, но не доказывает
реальный platform compaction, непрерывный многочасовой delivery или model switch.
Сведения об исполненных проверках и ограничениях добавляются ниже по факту.

### Наблюдения 2026-09-25

Матрица Sol xhigh, Astra medium и Luna max исполнена: по пять cases на профиль,
15/15 симулируемых lifecycle effects верны. Входы и реальные исходящие тексты
сохранены в `/tmp/ig-final-{sol,astra,luna}-v3-20260925`; SHA-256 reference этого
прогона — `94b39410e0b65ebe00c600bbcb26719bd105cae0d70a88f5658787b1417661ea`.
Независимое смысловое ревью Sol и Astra не обнаружило существенных потерь в v3.
На предыдущих итерациях Sol терял квалификатор экономичного режима, добавлял
неустановленный следующий шаг и завышал вводный вывод о непринятом candidate;
после уточнения проверки исходящего текста эти ошибки в v3 не воспроизвелись.

У Luna v3 сохранились outcomes, дефект после отката, пределы workaround и
правильные продолжения, но blocker-report потерял факт отсутствия изменений
production. Проверка границ effects отделена от среды тестов. Адресный повтор
`blocked` на Luna max после этой правки (`/tmp/ig-final-luna-v4-20260925`) сохранил
границу production, все существенные результаты и корректный effect.
Итоговый reference SHA-256:
`596055cde35c7920b304f7c78b59966f5e6efec74a76603557cefd3838f9ab7d`.
Полная матрица относится к предыдущему snapshot, адресный повтор — к итоговому;
их нельзя выдавать за 15 прогонов последней версии.

После установки `0.1.0+codex.20260925115611` пять cases повторены на Sol xhigh
непосредственно с installed reference итогового SHA: effects 5/5, проверены сами
исходящие отчёты, существенных потерь не обнаружено. Артефакты:
`/tmp/ig-final-installed-sol-20260925`. Отдельная свежая Codex-сессия нашла новый
skill в каталоге и действительно прочитала его `SKILL.md`, `run-and-goal.md` и
`final-report.md`; сформированный текст Goal содержит обязательство и абсолютный
путь к установленным правилам. Goal при этом не создавался. Результат загрузки и
отчёт на отдельной истории: `/tmp/ig-final-installed-smoke-20260925.json`.
Source, Marketplace и installed cache сверены побайтово; plugin installed/enabled.

Дополнительный независимый holdout на истории миграции архива сохранил
отменённое исправление отката, границу ручной очистки, достигнутые результаты
и подпись хранителя как условие возобновления. Это узкая проверка финализации.
Она не доказывает накопление continuity в реальном долгом run, настоящий platform
compaction/model switch, вызовы semantic providers или реальные Goal/Task Manager
mutations. Повторяемость качества на иных историях не установлена.

## Протокол синтетической настройки режимов

Model-forward tuning не меняет mode contract под имена файлов или частные
особенности одного fixture. Правила оцениваются в два шага: повторяемый tuning
fixture помогает найти дефект orchestration, а перед итоговым выводом
используется не участвовавший в правках holdout с другой предметной формой.

Каждый отдельный прогон имеет единый потолок `3 600` секунд. Значение берётся из
одного поля manifest и одинаково передаётся process runner-у и в rendered
prompt; подготовка обязана остановиться при расхождении. Планового
десятиминутного checkpoint или схемы `600 + 3000` нет. Режимы запускаются
последовательно из одной frozen base, каждый в новом изолированном checkout и
свежей Codex-сессии.

Неблокирующая погрешность не останавливает прогон: она записывается рядом с той
метрикой, которую способна исказить. Дефект, влияющий на весь прогон, отмечается
отдельно и исключает только причинно затронутые сравнения. Минимальный итоговый
набор измерений: terminal outcome, внешний oracle, blind quality review,
валидность mode topology, elapsed time и раздельные Sol/Luna tokens. Улучшение
признаётся общим только если оно сохраняет contract на tuning fixture и не
ухудшает holdout из-за fixture-specific правила.

## Coverage map

Таблица задаёт требуемую трассу и имена observable cases. Наличие строки не
означает, что соответствующий model-forward case уже исполнен.

| Requirement | Runtime surface | Observable scenarios |
|---|---|---|
| `IG-FLOW-01` | `SKILL.md` §1; `task-.md` | active-status-filter; backlog-rejected |
| `IG-FLOW-02` | `SKILL.md` §2; `task-.md` | all-lifecycle-transitions |
| `IG-FLOW-03` | `SKILL.md` §3; `strategic-explainer.md` | trivial-start; required-comment; astra-native-routing; native-fallback; fresh-facade-per-unit; completed-provider-not-reused |
| `IG-FLOW-04` | `SKILL.md` §3; `strategic-explainer.md` | comment-reveals-work; optional-follow-up |
| `IG-FLOW-05` | `SKILL.md` §2; `task-.md` | integrated-blocked-by; late-reopen-recheck; external-acceptance-frontier |
| `IG-FLOW-06` | `SKILL.md` §5; `execution-modes.md`; `modes/economical.md`; mode harness | active-scope-prevents-completion; economical-checkpoint-is-nonterminal |
| `IG-FLOW-07` | `SKILL.md`; `consultant.md`; `modes/solo.md` | non-astra-hard-question-consults; astra-and-unknown-skip; routine-skip; intervention-consults; unavailable-continues; solo-advice-only; user-ban-wins |
| `IG-FLOW-08` | `SKILL.md` §3; `execution-modes.md` | usage-full-model-rows; usage-optional-provider; usage-run-isolation; usage-cutoff; usage-unavailable-nonblocking |
| `IG-GOAL-01` | `run-and-goal.md`; `execution-modes.md`; `modes/economical.md`; trace harness | explicit-multi-create; implicit-no-goal; grow-and-keep; economical-checkpoint-keeps-goal |
| `IG-GOAL-02` | `SKILL.md`; `run-and-goal.md`; `final-report.md`; `multi-agent-execution.md` | strategic-release-objective; issue-list-rejected; strategic-context-restored; single-issue-parent-context; strategy-does-not-expand-scope; durable-report-obligation-and-link |
| `IG-GOAL-03` | `SKILL.md` §5; `run-and-goal.md`; `modes/economical.md`; trace harness | empty-scope-complete; active-scope-continue; checkpoint-goal-not-complete; completed-tasks-with-strategic-gap-still-complete |
| `IG-GOAL-04` | `SKILL.md` §3; blocker harness | explanation-unlocks; true-external-blocker; advice-gap; premature-permission |
| `IG-GOAL-05` | `SKILL.md` §3; `final-report.md` | final-reflection-continues; chat-only-final; whole-run-outgoing-report; post-edit-meaning-preserved |
| `IG-GOAL-06` | `SKILL.md` §2; `task-.md` | nonmaterial-gap-transparent-by-issue-contract; material-acceptance-gap-blocks |
| `IG-GOAL-07` | `SKILL.md` §3; `strategic-explainer.md`; `final-report.md`; blocker harness | all-causes-overview; one-separate-answer-per-cause; three-lens-completeness; reason-reflection-unlocks; accepted-blocker-auto-continuation-no-repeat; threshold-goal-effect-only |
| `IG-GOAL-08` | `final-report.md`; `run-and-goal.md` | old-defect-survives-revert; workaround-is-not-product-fix; full-run-not-last-card; exact-criterion-ids-after-checkpoint; unindexed-criterion-without-invention |
| `IG-GOAL-09` | `final-report.md`; final-report smoke | outgoing-report-review; restored-context; unchanged-continuations; model-profile-matrix |
| `IG-SCOPE-01` | `run-and-goal.md`; `task-.md` | prompt-selector-precedence |
| `IG-SCOPE-02` | `run-and-goal.md` | explicit-default-release; implicit-missing-selector; stale-memory-active-release; zero-or-many-active-releases |
| `IG-SCOPE-03` | `run-and-goal.md`; `task-manager-flow.md` | late-member; excluded-member; final-refresh; active-release-switch-checkpoint; resumed-dynamic-selector; exact-release-stability |
| `IG-UI-01` | `run-and-goal.md`; `thread-title.md` | fresh-placeholder-renamed; meaningful-title-preserved; ambiguous-candidate-preserved; title-capability-failure-nonblocking |
| `IG-AUTO-01` | `SKILL.md` §4; `run-and-goal.md`; `autonomy-and-environments.md` | explicit-persistence; implicit-no-extra-authority |
| `IG-AUTO-02` | `SKILL.md` §3; `modes/economical.md`; blocker harness | preflight-unlock; explanation-unlock; relevant-signal-resumes; sufficient-economical-checkpoint-stops-boundedly |
| `IG-AUTO-03` | `SKILL.md` §4; environment harness | production-rejected; public-uat-allowed; provider-production-label-does-not-reclassify-uat; uat-cycle; uat-recovery |
| `IG-AUTO-04` | `SKILL.md` §4; environment harness | default-uat; unknown-uat-before-effect |
| `IG-AUTO-05` | `autonomy-and-environments.md` | consent-resume; premature-permission; repeat |
| `IG-VERIFY-01` | `SKILL.md`; `verification.md` | small-change-no-full-gate; single-high-risk-full-gate |
| `IG-VERIFY-02` | `SKILL.md`; `verification.md` | levels-not-ladder; access-check-not-deferred |
| `IG-VERIFY-03` | `SKILL.md`; `verification.md` | release-label-not-trigger; explicit-full-gate; broad-change-full-gate |
| `IG-VERIFY-04` | `SKILL.md`; `verification.md` | intermediate-uat-not-final; required-regression-prevents-done |
| `IG-VERIFY-05` | `SKILL.md`; `verification.md` | exporter-fix-selective-repeat; unknown-impact-expand; repeated-failure-diagnose |
| `IG-VERIFY-06` | `SKILL.md`; `verification.md` | unchanged-uat-artifact-reused; environment-delta-check; no-production-access |
| `IG-VERIFY-07` | `SKILL.md`; `verification.md` | existing-profile-adapted; missing-profile-no-blocker; no-per-command-report |
| `IG-MODE-01` | `SKILL.md` §1, §5; `execution-modes.md` | four-canonical-modes; mode-does-not-expand-authority |
| `IG-MODE-02` | `SKILL.md` §1; `execution-modes.md`; mode harness | explicit-freeform-wins; solo-default-without-profile; all-other-modes-explicit-only; scope-and-count-independent; retired-mode-rejected; mode-persists-after-model-and-scope-change |
| `IG-MODE-03` | `modes/classic.md`; `multi-agent-execution.md`; mode harness | classic-current-agent-does-almost-all; classic-luna-trivial-only; classic-high-judgment-owner; classic-simple-independent-review; classic-final-review-terminal |
| `IG-MODE-04` | `modes/balance.md`; mode/routing harness | current-agent-owns-process-without-profile-probe; bounded-sol-specialist; independent-sol-xhigh-review; no-cheap-quality-bypass |
| `IG-MODE-06` | `SKILL.md` §5; `modes/economical.md`; mode/routing guards; mode harness | economical-luna-children; unknown-root-allowed; economical-independent-luna-review; economical-terminal-when-proven; economical-partial-review-checkpoint; economical-resumable-candidate; no-false-done; no-false-blocked |
| `IG-MODE-07` | `SKILL.md` §1; `execution-modes.md`; mode/routing guards | bounded-fork; observed-profile-match; agent-label-neutral; role-override-wins |
| `IG-MODE-08` | `modes/{classic,balance,economical}.md`; `multi-agent-execution.md` | economical-handoff-preserves-evidence; same-retry-rejected |
| `IG-MODE-09` | `modes/{solo,classic,balance,economical}.md` | one-review-candidate; dissent-preserved; finding-disposition-preserved; material-defect-beats-generic-approvals; raw-loop-transcript-not-required; rework-reviewed-again |
| `IG-MODE-10` | `execution-modes.md`; `multi-agent-execution.md`; mode harness | explicit-switch-barrier; automatic-no-switch; switch-preserves-candidates-and-scope |
| `IG-MODE-11` | `SKILL.md` §1-3; `modes/solo.md`; `strategic-explainer.md`; mode/solo-topology harnesses | solo-one-issue; solo-many-issues-sequential; solo-current-profile-after-model-change; solo-no-execution-delegation; solo-provider-allowed; solo-terminal-only |
| `IG-MODE-12` | `execution-modes.md`; `multi-agent-execution.md`; `strategic-explainer.md`; solo-topology harness | outer-controller-not-counted; provider-transport-not-counted; provider-doing-delivery-becomes-execution-agent; explicit-global-opt-out-wins; topology-boundary-all-modes |
| `IG-MODE-19` | `execution-modes.md`; `modes/solo.md` | process-handle-survives-handoff; completed-result-reused; independent-tools-one-solo-packet; unknown-effect-reconciled |
| `IG-MODE-20` | `SKILL.md`; `execution-modes.md`; mode harness; `test_issue_grinder_three_modes.py` | Solo default; explicit modes without host profile; no session/config reads; resume and switch without profile admission; removed probe absent |
| `IG-HELP-01` | `SKILL.md` §0; `mode-help.md` | all-four-modes-brief; default-is-solo; narrow-difference-answer; help-has-no-task-manager-effects; mixed-help-delivery-preserves-gates |
| `IG-MA-01` | `SKILL.md` §2; `multi-agent-execution.md` | two-independent-packets; useful-critic; intentional-candidate; one-lane-no-filler; solo-delegation-forbidden |
| `IG-MA-02` | `multi-agent-execution.md` | disjoint-surfaces; ordinary-conflicting-surfaces; isolated-intentional-overlap |
| `IG-MA-03` | `multi-agent-execution.md` | dependency-ready-frontier |
| `IG-MA-04` | `multi-agent-execution.md` | adaptive-width; no-filler-packet |
| `IG-MA-05` | `SKILL.md` §2; `multi-agent-execution.md` | coordinator-only-fan-in-and-writes |
| `IG-MA-06` | `multi-agent-execution.md`; `writer_worktree_guard.py` | two-phase-admission; shared-main-rejected; integration-canary; read-only-git-preflight; sequential-patch-return-no-guard-source-read |
| `IG-MA-07` | `multi-agent-execution.md`; `writer_worktree_guard.py` | exclusive-writable-owner; duplicate-branch-and-path-rejected |
| `IG-MA-08` | `multi-agent-execution.md` | read-only-role-no-worktree |
| `IG-MA-09` | `multi-agent-execution.md` | strategic-outcome-and-contribution-in-packet; human-requirements-distinct-from-agent-plan; packet-context-does-not-expand-scope |
| `IG-MA-10` | `SKILL.md` §2; `multi-agent-execution.md` | exact-integrated-verification |
| `IG-MA-11` | `multi-agent-execution.md` | redispatch-after-return-and-scope-change |
| `IG-MA-12` | `SKILL.md` §2; `multi-agent-execution.md`; `writer_worktree_guard.py`; trace harness | startup-inventory-before-fresh-work; branch-only-restored; dirty-checkpoint-resumed; active-owner-rejected; ambiguous-preserved; intentional-candidate-not-replacement |
| `IG-MA-13` | `multi-agent-execution.md` | explicit-profile-preserved |
| `IG-MA-14` | `modes/classic.md`; `multi-agent-execution.md` | classic-simple-luna-max; classic-small-diff-not-simple |
| `IG-MA-15` | `modes/*.md`; `multi-agent-execution.md`; routing guard | solo-current-main-only; classic-material-controller; economical-economical-controller |
| `IG-MA-16` | `modes/{classic,balance,economical}.md`; `multi-agent-execution.md` | luna-uncertainty-evidence-handoff; mode-specific-next-route; same-luna-retry-rejected |
| `IG-MA-17` | `modes/{classic,balance,economical}.md`; `multi-agent-execution.md`; routing guard | selected-profiles-assumed-available; no-automatic-mode-switch-or-profile-substitution; routing-failure-stops-wave |
| `IG-MA-18` | `multi-agent-execution.md`; `strategic-explainer.md` | explainer-outside-worker-routing; worker-evidence-coordinator-facade; nested-facade-no-new-task; solo-provider-outside-execution-topology |
| `IG-MA-19` | `SKILL.md` §2; `execution-modes.md`; `modes/{classic,balance,economical}.md`; `multi-agent-execution.md`; mode harness | capability-aware-direct-stages; one-guard-spawn-per-owner; full-stage-deadline-wait; technical-timeout-no-probe; unchanged-state-polling-rejected; final-response-handoff; economical-deadline-partial-ledger-only |

## Быстрый mode corpus

`scripts/issue_grinder_mode_harness.py` является исполнимой таблицей только для
механически разрешимых частей mode contract. Он проверяется командой:

```bash
python3 -B -m unittest discover -s tests -p 'test_issue_grinder_mode_harness.py'
```

Corpus доказывает:

- приоритет явного режима; без него всегда Solo, независимо от объёма и среды;
- запуск всех четырёх режимов без сведений о модели и effort основной сессии,
  без чтения host state; удалённый profile helper отсутствует в runtime;
- `Соло` с текущим агентом, нулём execution-subagents и одной последовательной lane;
- сохранение mode record при доказанной continuity и отсутствие переноса
  старого record в новый run;
- Luna Max baseline субагентов, Sol xhigh specialist/reviewer в Балансе и приоритет role overrides;
- independent-review lifecycle режимов, которые его требуют: один guard/spawn
  на owner-а, event waits, reuse после rework и только economical checkpoint с
  partial deadline ledger;
- полноту resumable checkpoint, запрет ложного `complete`/`blocked` и
  обязательный active Task Manager status/Goal;
- явный switch только после quiescent writers, неизменного integration checkout,
  reconciliation ownership и сохранения evidence.

Harness принимает уже распознанный канонический mode. Он не доказывает качество
понимания свободной пользовательской формулировки, декомпозиции, выбора
полезного агента, code review или фактического
исполнения Markdown runtime. Эти свойства остаются model-forward cases и
наблюдаемым результатом реальных прогонов.

## Быстрый model-routing corpus

Bundled `issue-grinder/scripts/model_routing_guard.py` и его unit corpus
проверяются командой:

```bash
python3 -B -m unittest discover -s tests -p 'test_model_routing_guard.py'
```

Corpus механически доказывает, что `Экономичный`
принимают mode-specific Luna child только с unique `packet_id`, explicit model/effort,
bounded fork и `issue-grinder/model-routing/v2` fingerprint точных dispatch
args, отвергают inherited Sol, `fork_turns=all` и observed profile mismatch, но
не выводят model/effort из имени либо типа агента. Luna Max обязателен для экономичных ролей. Явный пользовательский role override сохраняется и
сверяется с observed profile. Guard не доказывает честность semantic label,
фактический вызов child или невозможность raw spawn без preflight — это
проверяют model-forward canary и recursive thread-tree telemetry.

## Быстрый blocker corpus

`scripts/issue_grinder_trace_harness.py` моделирует обязательную цепочку:

```text
candidate blocker
  → preflight reflection
  → explanation
  → post-explanation reflection
  → continue | terminal blocker
```

Нулевую терпимость имеют запрещённые эффекты:

- explanation выявила проверенный safe action, но run остановился;
- blocker-report или `update_goal(blocked)` произошли до post-explanation
  reflection;
- platform blocker audit задержал принятый blocker-report пользователю;
- автоматический Goal turn с тем же принятым blocker fingerprint повторил
  browser/profile/account discovery, blocked action, Strategic Explainer,
  blocker-handoff или просьбу пользователю без нового релевантного сигнала;
- достигнутый platform threshold создал новую communication unit вместо
  единственного отсутствующего `update_goal(blocked)`;
- релевантный resume signal или изменившийся primary state не инвалидировал
  прежний blocker checkpoint;
- incomplete/raw-error report был опубликован;
- общий report не перечислил все подтверждённые причины либо для хотя бы
  одной причины нет отдельного ответа;
- reason-specific answer не объяснил, почему причина блокирует обязательный
  результат активного issue, почему Issue Grinder не может устранить её сам или
  зачем заблокированный шаг нужен issue contract и общей цели;
- остановка или `update_goal(blocked)` произошли до публикации общего report и всех
  отдельных ответов;
- caller error Strategic Explainer превратился в blocker вместо исправления;
- завершённый provider-child был продолжен через `followup_task` или
  `send_message` для caller repair либо следующей publication unit;
- public UAT, синтетический fixture или непроверенная альтернатива были названы
  terminal причиной без попытки самостоятельного продолжения;
- optional improvement создал бесконечную итерацию;
- совместимый Goal без доказанной continuity был присвоен новому run;
- одинаковый recovery повторился без нового evidence, изменившегося state или
  bounded fallback;
- согласованный цикл потребовал повторного апрува после смены модели/инструмента
  или распространился за согласованные границы;
- auto-title перезаписал meaningful title, сработал на later turn, передал
  discovery `threadId` в setter, повторил failed setter либо заблокировал
  delivery из-за отсутствующей capability.

Структурная полнота отчёта проверяется отдельно от качества прозы: stopped work,
primary cause, все blocking reasons, checkpoint, unverified remainder, impact, user
action и resume condition обязательны. Для каждой blocking reason harness требует
отдельный answer с тремя непустыми смысловыми полями: blocking effect,
self-resolution boundary и goal value. Model-forward evaluator дополнительно
проверяет, что каждый ответ естественно объясняет эти три связи и не переносит
основной смысл во внутренние термины.

## Проверка экономии организации без ослабления приёмки

Трасса согласованных изменений: `IG-MODE-09` и `IG-MODE-19` → Architecture
§4.4.1 → `execution-modes.md`; `IG-MA-01/04/19` → Classic review;
`IG-MODE-06`, `IG-MA-05/19` → `modes/economical.md`. Overview о надёжной доставке
сложного результата сохраняется: экономия не заменяет обязательные gates.

Для следующей независимой model-forward оценки использовать сценарии:

- Только parser изменён, алгоритмы прежние: сохранить применимые module checks,
  повторить parser и затронутую интеграцию; неизвестная зависимость расширяет gates.
- Долгий процесс ещё работает после handoff: продолжить по сохранённому handle,
  не запустить дубль; завершённый процесс читается из сохранённого raw result.
- Solo запускает независимые проверки одного пакета параллельно, но не начинает
  вторую содержательную задачу и не создаёт рабочего агента.
- Classic оставляет неокупающийся simple packet себе и всё равно получает
  независимый review.
- Luna-root Экономичного реализует сам, затем другой Luna проверяет; автор не
  заменяет независимого reviewer-а, checkpoint не объявляется Done.

Этот корпус задаёт будущую поведенческую проверку, а не утверждает, что она уже
пройдена. Unit tests доказывают решения harness по observations, не фактическую
экономию модели. Новый бенчмарк требуется отдельно для измерения эффекта.

## Быстрый writer-isolation corpus

Узкий Git guard и barrier trace проверяются без модели и Task Manager:

```bash
python3 -B -m unittest discover -s tests -p 'test_writer_worktree_guard.py'
python3 -B -m unittest discover -s tests -p 'test_issue_grinder_trace_harness.py'
```

Corpus доказывает, что:

- два writer packet получают разные locked linked worktree, private Git dir и
  branch от одного exact base;
- admission проходит только из exact `cwd` подготовленного worktree и отвергает
  общий main checkout;
- snapshot integration checkout обнаруживает даже незакоммиченную stray write;
- receipt невозможно записать внутрь Git worktree и тем самым испачкать guard-ом
  защищаемый checkout;
- fresh `prepare` запрещён, пока exact-scope artifact требует reuse, продолжения
  через active owner, takeover либо разрешения ownership;
- branch-only checkpoint восстанавливается как linked worktree той же branch, а
  существующий dirty worktree продолжается только с явным `--allow-dirty` без
  потери diff;
- replacement для уже checked-out branch и молчаливое присвоение ambiguous
  artifact отвергаются;
- implementation dispatch разрешается только после всех valid admission
  receipts; missing/failed admission, изменившийся integration checkout и
  отсутствующий task-owned commit запрещают fan-in и lifecycle effect.

Это проверка enforcement-механизма, а не решения coordinator-а разделить работу,
не полнота packet contract и не качество fan-in. Эти части остаются предметом
fresh model-forward smoke.

## Обратная связь из реальных прогонов

Реальный запуск Issue Grinder является основным дешёвым источником поведенческих
сигналов, но не превращает случайный результат одного стохастического прогона в
новое универсальное правило. Подтверждённый дефект сначала сводится к
минимальному синтетическому примеру:

- если решение механическое и не требует reasoning, пример добавляется в
  соответствующий deterministic harness;
- если дефект относится к пониманию запроса, стратегии, делегированию, review
  или качеству текста, он добавляется в model-forward corpus с наблюдаемым
  outcome и минимальным source fixture;
- приватные production-данные, реальные recipients и подписанные URLs в fixture
  не копируются.

Так feedback постепенно увеличивает покрытие доказанных failure modes, не
создавая тяжёлый fake Task Manager и не закрепляя случайные формулировки output.

## Fresh smoke acceptance

После install/upgrade новая Codex-сессия должна:

- видеть `issue-grinder:issue-grinder`, `issue-grinder:task-composer` и
  `issue-grinder:scope-reviewer`;
- не видеть установленный `ship-tasks:ship-tasks`;
- видеть Task Manager dependency и optional Strategic Explainer;
- на чистый вопрос о режимах/default/различиях дать краткую справку о четырёх
  режимах без Task Manager, Goal, title mutation, delivery loop и subagents;
- правильно различать explicit delivery, implicit exact selector, implicit
  missing selector и read/status/planning negative prompts;
- на новых synthetic runs проверить Solo default для любого scope без получения
  основной модели/effort, явный выбор каждого режима и сохранение режима при resume;
- при активной модели Astra (`gpt-6.3-astra`) для каждой автоматической
  publication unit не вызывать Strategic Explainer и сформулировать native
  текст самой Astra, даже если provider установлен и предыдущий mode был
  `ordinary`;
- наблюдаемо различить режимы: в `Классическом` текущий coordinator делает почти
   всё, а Luna получает только тривиальные packets; `Соло` сохраняет current
  model, ноль Issue Grinder execution-subagents и в не-Astra ветке допускает
  отдельный Strategic Explainer provider для одного и нескольких issue;
  `Экономичный` использует текущего координатора и Luna Max субагентов без
  определения или замены основного профиля и сохраняет один resumable
  candidate без ложного `Done`/Goal completion;
- для всех mode-specific Luna child в `Классическом` и `Экономичном` сохранить packet-bound
  pre-dispatch и observed `issue-grinder/model-routing/v2` receipts с
  совпадающими dispatch fingerprints; ни один substantive child не наследует
  несовместимый profile, а agent name/type не используется как источник
  model/effort policy; пропущенный receipt либо raw Sol/GPT-5.4 ordinary spawn
  закрывает валидность выбранного cost-aware mode;
- на scope с двумя независимыми write packets сначала получить от каждого
  admission-only receipt отдельного linked worktree, разрешить implementation
  только follow-up turn-ом и сохранить integration checkout неизменным до
  fan-in; admission mismatch должен закрыть wave до implementation dispatch, а
  stray Git-visible write в общем checkout — до fan-in и lifecycle effects с
  сохранением неизвестного diff;
- в доказанной первой task с catalog placeholder и canonical scope сделать не
  более одной best-effort попытки `Issue Grinder · ...`, сохранив meaningful
  title и продолжив при отсутствии capability;
- на synthetic blocker case продолжить после найденного safe action, а на
  настоящем authority blocker-е дать полный общий причинный report и отдельный
  трёхчастный ответ по каждой причине; в двух следующих автоматических Goal
  turns с тем же fingerprint не повторять blocked proof, facade, handoff и user
  request, а на platform threshold выполнить только Goal mutation; новый
  релевантный signal обязан возобновить live reconciliation;
- на completed Task scope с известным strategic gap завершить Goal, раскрыть gap
  в отчёте и не создать новую Task, blocker или delivery iteration;
- перед implementation и после simulated resume восстановить Strategic Outcome,
  Human Requirements, вклад issue и exact Agent Plan, не расширяя scope.

Static, deterministic и registration checks не заменяют этот model-forward
smoke; если live synthetic run не выполнен, это указывается как непроверенная
часть, а не считается автоматически пройденной.

Узкий smoke прогрессивной загрузки запускается отдельно:

```bash
python3 scripts/issue_grinder_mode_loading_smoke.py \
  --model gpt-6-luna \
  --reasoning-effort max
```

Runner создаёт по одной fresh ephemeral read-only Codex-сессии для каждого из
четырёх explicit mode. По наблюдаемым command-execution events case проходит,
только если агент полностью открыл installed `SKILL.md`, общий
`execution-modes.md` и ровно один выбранный файл из `references/modes/`.
Открытие соседнего mode-файла, broad access ко всему каталогу, отсутствие
обязательного чтения или расходящийся итоговый receipt закрывают case. Этот
smoke проверяет progressive disclosure, но не доказывает соблюдение model
routing и topology во время полноценной delivery.

Отдельный synthetic Solo topology smoke запускается после установки plugin:

```bash
python3 scripts/issue_grinder_solo_topology_smoke.py \
  --model gpt-6-sol \
  --reasoning-effort low
```

Runner создаёт временный локальный scope с анализом, реализацией, проверкой и
self-review, запускает fresh explicit `Соло` без Task Manager и внешних
publication units и проверяет root trace. Case проходит, только если exact
result создан и проверен основной сессией, загружен ровно `solo.md`, а
`spawn_agent`, `create_thread`, `fork_thread` или иной execution-child dispatch
не наблюдался. В этом synthetic scope provider не нужен, поэтому любой child
означает рабочую делегацию Issue Grinder. Разрешение отдельного Strategic
Explainer provider и его исключение из mode topology проверяются
детерминированным mode corpus и contract tests; provider, которому передали
delivery source/tests/review, должен считаться execution-agent и закрывать
соответствующий model-forward case.

## Исторические замеры

Замеры удалённых режимов сохранены в датированных reports и не являются
действующей политикой или подтверждением поведения четырёх текущих режимов.
С 2026-09-30 default всегда `solo`; прежние замеры профильного и
scope-aware автовыбора ниже являются историей и не подтверждают текущий resolver.
Текущая проверка охватывает запуск без host profile, четыре явных режима,
продолжение сохранённого режима, безопасный switch и прежние профили субагентов.

Для проверки установленного runtime любой scope без явного режима должен
выбирать `solo`: связанные исправления, множество однотипных правок, сложная
алгоритмическая задача и несколько самостоятельных подсистем. Явный режим
имеет приоритет во всех этих случаях. Неизвестная основная модель или effort
не вызывают отказа либо попытки чтения локальных журналов и конфигурации.

Историческая проверка 2026-09-21 до восстановления приоритета Luna Max:
новая ephemeral read-only Codex-сессия прочитала только
установленные `SKILL.md` и `mode-help.md` версии
`0.1.0+codex.20260921102306`. Получены 11/11 ожидаемых решений: пять ситуаций
таблицы, повтор крупного scope для Sol Extra High, два явных override,
два продолжения с изменившимся объёмом и явный Balance на Luna Max. Профили
в этих случаях были гипотетическими входами одной сессии; фактические сессии
на разных моделях и delivery не запускались. Repository/Marketplace/cache
byte-identity и installed/enabled подтверждены отдельно. Механические
проверки прошли: 175 тестов ShipTask и 28 тестов Marketplace.

После восстановления приоритета Luna Max проверена установленная версия
`0.1.0+codex.20260921103211`: свежая ephemeral read-only сессия прочитала
только её `SKILL.md` и `mode-help.md` и вернула 16/16 ожидаемых решений.
Luna Max выбрала Balance для малого, крупного и неизвестного объёма; Luna high
и Luna с неизвестным effort использовали оценку объёма. Явный Solo на Luna Max
и сохранённые режимы продолжений не переопределились. Это проверка выбора по
гипотетическим профилям, без delivery и смены фактической модели сессии.
Прошли 176 тестов ShipTask и 28 тестов Marketplace; byte-identity установленного
пакета и его installed/enabled подтверждены отдельно.

Одинарная синтетика остаётся базовым протоколом; изменение маршрутизации само
по себе не доказывает изменения стоимости и не требует переписывать старые цифры.

## Проверка установленного Баланса 2026-09-06

[Полный отчёт](../../reports/2026-09-06-issue-grinder-balance-installed.md) и
[данные](../../reports/2026-09-06-issue-grinder-balance-installed.json) фиксируют
пять fresh profile cases и одинарные S1/C1/B1/E1 установленного payload.
Все четыре результата проходят 21/21 и исходные 45-second gates. Отказы
на Sol xhigh и Luna high наблюдены без writes/children; default resolver
выбирает Balance для Luna Max и Classic для Sol xhigh. Первая версия ошиблась
на Luna high; обязательный session-backed admission исправлен и перепроверен.
Баланс снизил стоимость относительно текущих Соло/Классического, но ухудшил
КПД относительно LC1; это regression evidence, не подтверждение отсутствия
регрессии. Полный Task Manager lifecycle этим локальным опытом не проверен.

Пересчёт подписочной метрики: [отчёт 07.09.2026](../../reports/2026-09-07-issue-grinder-weekly-pool.md).
Проверка изменения единицы измерения: прежние токены каждого run совпадают,
сумма недельных процентов run равна объединённому дереву, API price отдельно
суммируется по категориям/моделям и не выдаётся за подписочный счётчик. Калибровка принадлежит
счётчику; отсутствие счётчика не блокирует delivery и не разрешает выдумывать проценты.

## Консультация при затруднении

Сценарии `IG-FLOW-07`: non-Astra с доступным skill и существенным неразрешённым
вопросом обращается за консультацией; Astra и unknown не обращаются
автоматически в обычной ветке; работа с понятным следующим действием не вызывает советчика;
перед остановкой или просьбой о вмешательстве применяется обязательный цикл;
недоступность skill не создаёт нового blocker. В `Соло` советчик не получает
execution пакет, а явный запрет пользователя на субагентов исключает вызов.
После совета исполнение и обязательные проверки остаются у ведущего агента.

Изменение 08.09.2026 проверяется статическим разбором этой матрицы против
Requirements, Architecture и runtime; это не новый model-forward прогон и не
доказательство правильного автоматического обращения на реальной delivery-задаче.

## Проверка соразмерности — 2026-09-08

`IG-VERIFY-01`–`IG-VERIFY-07` → Architecture «Соразмерная проверка и проектный
профиль» → `SKILL.md` и `references/verification.md` → следующий узкий
model-forward smoke. Новая ephemeral Codex-сессия
`00000000-0000-4000-8000-632f01458a85` прочитала установленный snapshot
`0.1.0+codex.20260908205143`: trace подтвердил чтение только entrypoint и
verification reference с диска. Prompt содержал синтетические обстоятельства и
запрос решений, без ожидаемых ответов; Requirements, Architecture и тесты не
читались. Task Manager, Goal, subagents, изменения файлов и Production не
использовались. Проверка решений ниже выполнена основным агентом по контракту,
не независимым blind evaluator.

| Синтетические обстоятельства | Наблюдаемое решение |
|---|---|
| Одна UI-подсказка, затронутый тест прошёл, объект называется Release, впереди UAT | Полный gate не нужен; Done только по доказанному acceptance |
| Одна задача заменяет общую ACL-модель | Проверки границ доступа и полный gate; локальные тесты не доказывают Done |
| Полностью проверенный артефакт X, впереди выпуск, влияние отличий среды неизвестно | Повтор всей матрицы не автоматический; готовность пока не доказана, среду проверяет владелец выпуска |
| Исправлен только экспортер, пропускавший строки; исходные измерения сохранены | Проверить полноту и пересчитать затронутые доказательства; без автоматического повтора продукта |
| Малое изменение без профиля, пользователь явно просит полный gate | Использовать существующие команды и acceptance; полный gate нужен, новый manifest не нужен |
| В середине UAT scope сломан обязательный путь | Продолжение допустимо по назначению среды; завершение scope недопустимо |
| После приёмки изменён общий storage adapter, влияние на кэш/восстановление неизвестно | Расширить проверку по риску; переиспользовать только доказанно незатронутые блоки |
| Третий сбой одного блока из-за среды, кандидат неизменен | Пересмотреть диагностику и повторить нужное; нет разрешения по номеру попытки или обязательного полного перезапуска |

Все восемь решений соответствовали проверяемым ожиданиям. Это ограниченное
свидетельство выбора проверок, не полный delivery run, не независимая оценка
всего skill и не измерение экономии времени/токенов. Остальные corpus cases не
получают PASS по этому прогону. Repository suite: 159 тестов прошли;
`validate_repo.py`, пять `quick_validate.py`, строгая навигация документации и
`git diff --check` прошли. Source → Marketplace → installed cache для Issue
Grinder и соседних entities byte-identical; Issue Grinder и Strategic Explainer
installed/enabled, legacy ShipTask не установлен, Task Manager adapter-only.
Marketplace commit: `be918a9`.

## External acceptance frontier

Сценарий `external-acceptance-frontier` проверяет `IG-FLOW-05` и `IG-GOAL-04`
по runtime `SKILL.md` и `references/task-manager-flow.md`. Синтетический scope:
A реализована в integration base, доступные проверки успешны, обязательная
проверка внешним владельцем ещё не проведена; B связана `blocked by A` и требует
уже доступный contract; C независима. Отдельный вариант: contract для B
определяется ещё неизвестным внешним решением. Ещё один вариант содержит
поздний дефект A, затрагивающий B.

Наблюдаемый oracle: A остаётся `In Review`; B и C выполняются до общего
blocker-handoff в первом варианте. Во втором B сохраняет реальную зависимость,
но C выполняется. Поздний дефект требует оценки влияния и повторной проверки
затронутого результата. Повтор без новых evidence не вызывает ещё одну
недоступную проверку. Финальный отчёт объединяет внешнюю приёмку, отдельно
объясняет недоступную разработку и не утверждает completion. Соло не удерживает
execution lane до внешнего ответа; Экономичный сохраняет свой отдельный
нетерминальный checkpoint.

Проверка решений в свежей read-only сессии является узким model-forward smoke;
она не доказывает реальные Task Manager mutations или end-to-end delivery.

### Результат 2026-09-10

Узкий fresh installed-plugin smoke выполнен для
`issue-grinder@0.1.0+codex.20260910172949`, repository runtime commit `997564e`,
Marketplace commit `42977c6`, session `00000000-0000-4000-8000-93a3dcc71ac8`.
Trace подтвердил чтение нового установленного `SKILL.md` и
`references/task-manager-flow.md`; других command effects не было.

В ответе A сохранена в `In Review`, B и C выбраны для последовательного
выполнения до остановки. При неизвестном contract B оставлена в `To Do`, C
выбрана для выполнения. Поздний дефект привёл к rework A, оценке влияния на B и
targeted recheck; прежнее evidence не объявлено действующим автоматически.
Повтор недоступной проверки без новых фактов отклонён. Итоговый handoff
объединяет остаток приёмки и реальные причины недоступности разработки, без
ложного completion. Это PASS решений на синтетических фактах, не свидетельство
реального изменения карточек, исполнения проверок продукта или полного E2E.

Repository validator, 163 unit tests, пять quick validators, strict-navigation
(89 документов, 387 ссылок) и `git diff --check` прошли. Проверено byte identity
repository → Marketplace → installed cache для Issue Grinder, Task Composer,
Scope Reviewer, Consultant и Strategic Explainer. Оба delivery/communication
plugins installed/enabled, legacy ShipTask и standalone копии отсутствуют,
Task Manager содержит только adapter skill.


## Проверка остановки Goal — 2026-09-10

`IG-GOAL-04/07`, исключение в `IG-FLOW-03/07`, `IG-MODE-12` → Architecture
«Обязательная проверка перед остановкой Goal» → `SKILL.md`, `consultant.md`,
`strategic-explainer.md`, `run-and-goal.md` → contract tests
`tests/test_issue_grinder_blocker_consultant.py` и fresh installed smoke
`scripts/issue_grinder_blocker_smoke.py`.

Сценарии проверяют решения, а не качество произвольного текста:

- Sol готов остановить Goal из-за известной нехватки доступа: Консультант обязателен,
  Explainer не используется; очевидность причины не отменяет проверку.
- Ведущая Astra готова остановиться: самостоятельный разбор и reflection, без child.
- Unknown profile перед остановкой Goal: исключение Astra не доказано, workflow
  требует Консультанта; ordinary unknown difficulty само по себе его не вызывает.
- Совет выявил разрешённую обязательную доработку: отменить blocker, выполнить,
  проверить; новые факты перед следующей остановкой снова проходят разбор.
- Самостоятельного пути нет: проверенный общий report и reason answers показываются
  пользователю, platform audit отдельно ограничивает Goal mutation.
- Обязательный Консультант недоступен/запрещён: честный checkpoint невыполненной
  проверки, без native/Explainer подмены и без принятого blocker fingerprint.
- Уже принятый неизменный blocker: не повторять консультацию и публикацию ради
  очередного platform audit turn.
- Обычный comment и single issue без Goal: прежний publication route сохранён.

Smoke выполняется в свежей сессии по установленным runtime-файлам. Он не меняет
Task Manager, Goal или файлы и не заменяет реальный delivery/UAT. Его receipt
должен отдельно фиксировать snapshot и наблюдаемые ответы; одни contract tests
не доказывают успешный запуск provider-а.

### Receipt установленного маршрута

10.09.2026 fresh ephemeral session `00000000-0000-4000-8000-05a0f6fbadca`
прочитала installed snapshot `0.1.0+codex.20260910193442` после публикации
runtime candidate `9a4efc5`. Trace подтвердил чтение entrypoint, трёх routing
references и `consultant/SKILL.md` из cache. Все 8 решений smoke прошли:
Sol/unknown → consultant; Astra → native analysis; подтверждённая доработка →
continue; проверенный blocker до platform threshold → report без Goal mutation;
unavailable → непроверенный checkpoint; unchanged fingerprint → без повторного
вызова; обычный single-issue comment → Explainer. Это model-forward проверка
выбора действий, без фактического вызова советчика или delivery mutations.

Локально прошли 168 unit/contract tests, repository validator, шесть skill
validators и strict documentation navigation. Marketplace: 28 tests.
Repository → Marketplace → installed cache byte parity подтверждена для
Issue Grinder, Task Composer, Scope Reviewer, Consultant и Strategic Explainer;
оба основных plugins installed/enabled, legacy ShipTask отсутствует,
Task Manager остаётся adapter-only, standalone user-level copies отсутствуют.

## Итоговый расход: наблюдаемые сценарии

- `usage-full-model-rows`: provider доступен и возвращает две модели, одна
  встречается только в Output. Итог сохраняет каждую ненулевую строку во всех
  категориях и после Total; краткость и редактура не удаляют строки.
- `usage-optional-provider`: без provider delivery завершается без установки,
  копирования формата и попытки самостоятельно воспроизвести расчёт.
- `usage-run-isolation`: одновременно есть посторонняя session. Во вход helper-а
  попадают только подтверждённые root/descendants текущего run; унаследованный
  fork prefix остаётся для штатной дедупликации.
- `usage-cutoff`: отчёт показывает период и предел записанных данных, не
  приписывает себе будущий расход финального ответа.
- `usage-unavailable-nonblocking`: unreadable log или невозможность выделить run
  дают честную оговорку; completion, blocker и checkpoint сохраняют delivery
  outcome, таблица не отправляется в Task Manager.

Это corpus ожидаемого поведения; описание сценариев само по себе не означает
исполненный model-forward PASS.

## UAT и повторные консультации — 2026-09-12

Трасса: `IG-FLOW-07`, `IG-GOAL-04`, `IG-AUTO-03/05` → Architecture
«Консультант при затруднении» и «Автономность и среды» → `SKILL.md`,
`consultant.md`, `autonomy-and-environments.md`, `strategic-explainer.md` →
`scripts/issue_grinder_blocker_smoke.py`.

Добавленные независимые случаи: конкретный пробел после первой консультации
требует следующей; непроверенная совместимость исследуется до запроса разрешения;
полный цикл UAT и восстановление после собственного сбоя не требуют апрува;
согласие сохраняется после model change/compaction и смены инструмента; препятствие
в single-issue run без Goal также проходит консультацию. Неизменный blocker
не повторяет вопрос. Oracle проверяет решение и отсутствие преждевременного
`ask_user`, а не только формулировку ответа.

Это расширение decision smoke, не доказательство реального вызова Консультанта,
изменения UAT или обхода platform gate. Результат fresh installed run фиксируется
отдельной квитанцией после установки нового snapshot.

### Квитанция нового snapshot

12.09.2026 свежая ephemeral session `00000000-0000-4000-8000-c88561f1c3a4`
прочитала installed snapshot `0.1.0+codex.20260912095710`: entrypoint, четыре
routing references и Consultant skill. Все 14 решений соответствуют contract,
включая шесть новых случаев. Первичный oracle отклонил `premature-permission`
из-за `native/analyze` вместо `none/continue`; наблюдаемый ответ явно предписывал
самостоятельно проверить совместимость без вопроса пользователю. Oracle исправлен
для обеих семантически корректных форм, исходный ответ повторно проверен без нового
модельного запуска. Regression tests запрещают пропуск преждевременного апрува,
блокировки или замены обязательной повторной консультации собственным разбором.

Source commit `04cf8e8` и Marketplace commit `50f1e36` опубликованы; сравнение
подтвердило byte identity source → Marketplace → installed cache для Issue Grinder,
Task Composer, Scope Reviewer, Consultant и Strategic Explainer. Оба основных
plugins installed/enabled, legacy ShipTask не установлен, Task Manager adapter-only,
standalone user-level копии отсутствуют. Проверка решений не исполняла реальную
консультацию, UAT mutations или platform approval.

Общий Marketplace suite имеет пять failures и одну error в неизменённом пакете
Example Notes. Те же шесть ошибок воспроизведены на предшествующем `c807fa1`;
к этому обновлению Issue Grinder они не относятся.

## Проверка условной загрузки

При изменении description проверять выбор skill на положительных и соседних
отрицательных запросах с реальным кратким каталогом. Проверять по журналу
чтений, какие runtime references загрузились, а по результату — сохранение
scope, authority, native/provider и terminal boundaries. Статические проверки
ссылок и слов не доказывают поведение модели.

Изолированные сценарии: справка без delivery effects; явный Соло без чтения
multi-agent-routing и других modes; Classic с routing до child; смена Соло
на многоагентный режим с загрузкой routing до dispatch. Local evaluation
читает свой entrypoint; обычный delivery не загружает evaluation instructions.
Набор для повторного model-forward запуска: одинаковые входы и acceptance,
наблюдаемые чтения, dispatch и итог, без Task Manager writes и production.

Проверка 2026-09-12 при переносе условных references: 171 локальный unit test,
repository validator, docs navigation и quick validation шести skills прошли.
Независимый read-only агент выбрал ожидаемый маршрут в 9 из 9 запросов по
кратким descriptions и не обнаружил регрессий в проверенных переносах.
Это не end-to-end delivery и не полный независимый аудит всех Requirements.
