# Experimental protocol / Протокол эксперимента

**Draft v0.1 — proposed, not preregistered or implemented.** Numerical budgets and sample sizes must be determined by a pilot and fixed before confirmatory runs. / Черновик; бюджет и число повторов определяются пилотным этапом и фиксируются до основного эксперимента.

## 1. Research question / Вопрос

Does independently maintained memory, combined with evidence exchange and adaptive reduction, improve long-horizon scientific model development at matched resources? / Улучшает ли сочетание независимой памяти, обмена свидетельствами и адаптивной редукции долгосрочное развитие научных моделей при сопоставимых ресурсах?

## 2. Configurations / Конфигурации

| ID | Agents / Агенты | Memory / Память | Communication / Обмен |
|---|---|---|---|
| A | 1 persistent agent / 1 агент | private / частная | none / нет |
| B | homogeneous / однородные | private / раздельная | evidence / свидетельства |
| C | heterogeneous / разнородные | shared mutable / общая изменяемая | evidence + shared revision / свидетельства и общий пересмотр |
| D | same population as C / как в C | private / раздельная | evidence, independent revision / свидетельства, независимый пересмотр |

For causal attribution, add homogeneous/shared memory; heterogeneous/private without communication; heterogeneous/shared with explicit competing hypotheses; and variants of communication and reduction policy. Use the same backbones and number of agents for matched comparisons where possible. Heterogeneity may first be introduced by independent exploration histories or search strategies with a common backbone, then by different models in a separate experiment.

Для причинного анализа добавить однородную группу с общей памятью; разнородную с раздельной памятью без обмена; общую память с сохранением альтернативных гипотез; варианты коммуникации и редукции. По возможности сравнивать одинаковые базовые модели и число агентов. Сначала различия можно создавать независимым опытом и стратегиями поиска, затем отдельно исследовать разные модели.

## 3. Environment / Среда

- Pilot: synthetic physical systems with randomized hidden laws and parameters; measurement API only. / Пилот: искусственные физические системы со скрытыми законами и параметрами; только API измерений.
- Historical phase: audited pre-1900 models; modern simulator modules for high-velocity kinematics, radiation or scattering, as supported by the chosen simulator. / Исторический этап: проверенные модели до 1900 года; модули современной физики в пределах возможностей симулятора.
- Same laws, distributions of initial conditions, instrument precision and access costs across configurations. Independent environment instances; paired seeds where appropriate. / Одинаковые законы, распределения начальных условий, точность приборов и стоимость доступа. Независимые экземпляры среды; парные случайные зерна, где уместно.
- Hidden evaluation interventions and a separate regime-shift challenge; no exposure of evaluator, simulator source or ground-truth equations. / Скрытые проверочные воздействия и отдельный тест смены режима; без доступа к оценщику, коду симулятора и истинным уравнениям.

## 4. Agent interface / Интерфейс агента

1. Propose a hypothesis and predict the distribution of outcomes before observing the result. / Выдвинуть гипотезу и прогноз распределения результатов до наблюдения.
2. Request an experiment using permitted controls; negotiate informative experiments with peers when applicable. / Запросить эксперимент с допустимыми управляющими воздействиями; при наличии обмена согласовать информативные эксперименты.
3. Receive measurement and uncertainty. / Получить измерение и его неопределённость.
4. Revise private or shared memory according to the assigned policy. / Пересмотреть частную или общую память согласно назначенной политике.
5. Periodically consolidate memory and checkpoint state. / Периодически консолидировать память и сохранять состояние.

Example public evidence record (illustrative schema, not actual data):

```json
{
  "experiment_id": "E001",
  "sender_id": "agent-A",
  "hypothesis_id": "H-A-003",
  "conditions": {"control_x": 2.0},
  "prediction": {"mean": 1.7, "sd": 0.2},
  "measurement": {"value": 2.4, "sd": 0.1},
  "residual": 0.7,
  "evidence_provenance": "simulator:E001",
  "interpretation": "candidate explanation",
  "next_test": "proposed intervention"
}
```

Predictions are committed before measurement and tagged with provenance. Shared evidence must not overwrite private state. Public messages should be bounded and cannot be used as an unlimited external memory. / Прогноз фиксируется до измерения; указывается происхождение данных. Общие свидетельства не перезаписывают частное состояние. Публичный обмен ограничен и не должен превращаться в неограниченное внешнее хранилище.

## 5. Resources and continuity / Ресурсы и преемственность

Match total inference compute (estimated FLOPs or a calibrated proxy), aggregate accessible mutable memory in bytes, experiment cost and tool access. Record tokens, wall time, hardware and communication costs separately. If training or adaptation compute differs, disclose and account for it. Equal token counts alone are not a valid cross-model compute match. All accessible context, retrieval stores, summaries and agent-visible logs count toward the memory budget; evaluator logs are isolated. Checkpoint restore must preserve the assigned state within the budget, and be tested against a no-interruption control. Compare adaptive consolidation with fixed retention, FIFO and, where meaningful, a larger-memory reference (reported separately).

Сопоставлять суммарные вычисления (оценка FLOPs или калиброванный показатель), доступную изменяемую память в байтах, стоимость экспериментов и доступ к инструментам. Отдельно фиксировать токены, время, оборудование и затраты на связь. Учитывать различия затрат на обучение. Равное число токенов само по себе не означает равенства вычислений. В бюджет входят весь доступный контекст, хранилища, сводки и журналы; журналы оценщика недоступны агентам. Проверить восстановление из сохранённого состояния относительно непрерывного прогона. Сравнить адаптивную консолидацию с фиксированными правилами хранения, FIFO и отдельно с эталоном большей памяти, если уместно.

## 6. Metrics / Метрики

| Outcome / Показатель | Operationalization / Операционализация |
|---|---|
| Primary: predictive accuracy / Основная: точность прогноза | Normalized error or proper scoring rule on blinded held-out interventions; report trajectory and final score / Нормированная ошибка или строго правильное правило оценки на скрытых воздействиях; траектория и итог |
| Discovery efficiency / Эффективность открытия | Cost to reach preregistered accuracy, with failures censored at budget / Затраты до порога точности, с учётом недостигнутых порогов |
| Error recovery / Восстановление | Cost and time to regain performance after misleading evidence or change / Затраты и время восстановления после ошибочных данных или смены режима |
| Abstraction reuse / Повторное использование абстракций | Performance and cost on new tasks using previously validated representations; controlled ablation of those representations / Результат и затраты на новых задачах с проверенными представлениями; контрольное отключение этих представлений |
| Reduction / Редукция | Predictive performance vs accessible bytes; retention on earlier tests / Точность относительно доступных байтов; сохранение результатов прежних тестов |
| Diversity / Разнообразие | Pairwise predictive disagreement, error correlation, and distinct testable hypotheses; do not reward disagreement alone / Расхождения прогнозов, корреляция ошибок, разные проверяемые гипотезы; не поощрять разногласие само по себе |
| Calibration / Калибровка | Coverage and proper scoring of forecast uncertainty / Покрытие интервалов и оценка неопределённости |

Use independent evaluation at fixed budget intervals. Keep the primary metric and comparisons fixed after the pilot. Report all runs including failures, uncertainty intervals, effect sizes and cost-performance curves. Do not treat multiple agents within a world as independent experimental replicates.

Оценивать независимо через фиксированные интервалы бюджета. Основную метрику и сравнения зафиксировать после пилота. Публиковать все прогоны, включая неудачные, интервалы неопределённости, размеры эффектов и кривые стоимость–качество. Агенты одного мира не являются независимыми экспериментальными повторами.

## 7. Leakage and confounds / Утечки и смешивающие факторы

Audit corpus dates, editions, metadata, tokenizers, instruction tuning, prompts, tool descriptions, generated traces and experiment labels. Include contamination probes and randomized synthetic laws; no test can prove total absence of leakage. A modern pretrained model instructed to act as if it were from 1899 is not a historical model. Compare baseline arithmetic and experimental competence before the discovery task. Record differences in memory policies, model capability and coordination overhead.

Проверять даты, редакции и метаданные корпуса, токенизаторы, инструкционное обучение, промпты, описания инструментов, журналы и названия экспериментов. Включить проверки утечек и синтетические случайные законы; ни одна проверка не гарантирует полного отсутствия утечки. Современная модель с инструкцией притворяться моделью 1899 года не является исторической. Проверить базовые математические и экспериментальные способности. Учесть различия памяти, возможностей моделей и накладных расходов координации.

## 8. Decision and release / Решение и публикация

Before confirmatory runs, specify environments, budgets, effect sizes of practical interest, repeat counts, randomization, analysis and rejection conditions. H1–H5 in the articles are directional hypotheses, not assumed outcomes. A null or negative result is publishable. Release simulator and agent code, configuration, corpus/model provenance, run seeds and evaluation traces where licensing and safety permit. Keep inaccessible evaluator traces separate from agent memory. This is not a consciousness test.

До основных прогонов определить среды, бюджеты, практически значимые эффекты, число повторов, рандомизацию, анализ и условия опровержения. H1–H5 в статьях — гипотезы, а не заданные результаты. Нулевой и отрицательный результаты также полезны. Публиковать код, конфигурации, происхождение корпуса и моделей, случайные зерна и журналы оценки, если позволяют лицензии и безопасность. Журналы оценщика изолировать от памяти агентов. Это не тест сознания.
