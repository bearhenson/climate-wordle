# 0003. A two-year word cycle

Date: 2026-12-17 · Status: Accepted

## Context
2026 had one word per date. For 2027 and beyond we wanted new words first, no word back for a long time, and a date that doesn't repeat last year's word.

## Decision
From 2027 the days step through the words in turn, new words first. Each year moves the same number of places along the list, and that step shares no factor with the list's length, so a date repeats a word only after hundreds of years.

## Consequences
- Two years of variety with no extra work, and the order is set by the list alone, with no server.
- Adding or removing a word reshuffles every day from 2027 on, so words are changed only by replacing an entry.
- Adding more words later means choosing a new cycle length that still shares no factor with the yearly step.
