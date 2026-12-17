# 0003. A 731-word cycle with fixed Earth Day and leap day

Date: 2026-12-17 · Status: Accepted

## Context
2026 had one word per date. For 2027 and beyond we wanted new words first, no word back for a long time, a date that doesn't repeat last year's word, and two fixed days that mean something: Earth Day and leap day.

## Decision
From 2027, 22 April is always EARTH and 29 February is always FROGS. Every other day steps through the other 731 words in turn, new words first. Leaving out the two fixed days, each year moves 364 places along the list, and since 731 and 364 share no factor, a date repeats a word only after 731 years.

## Consequences
- Two years of variety with no extra work, and the order is set by the list alone, with no server.
- Adding or removing a word reshuffles every day from 2027 on, so words are changed only by replacing an entry.
- Adding more words later means choosing a new cycle length that still shares no factor with 364.
