# Divergence Stocks — акционная стратегия на MOEX

Алгопак-ориентированная стратегия на акциях MOEX (AFKS, AFLT, CHMF, BELU).
Использует orderstats + obstats + tradestats из Алгопака (БД moex_algopack на 10.0.0.60).

## Данные
- **ClickHouse:** 10.0.0.60:8124, database=moex_algopack
- **Таблицы:** orderstats, obstats, tradestats, volume_surge
- **Период:** 2020-01-03 → 2026-06-18

## Стратегия
- Текущая: divergence на 3 тикерах (AFKS, AFLT, CHMF)
- Планируется: добавить orderstats/obstats фичи

## Портфель стратегий
- Этот проект + TQA-MOEX (Phase 5, фьючерсы) объединяются в портфель стратегий
