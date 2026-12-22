# PYCSON Footprints

Selected engineering footprints and architecture notes for the PYCSON project.

PYCSON is an AI-assisted CS2 / CSGO skin market research and decision-support system.

## Research update · 22 December 2026

**[PYCSON 2.5.3 · When 31 of 32 bids disappeared](milestones/2026-12-22-pycson-2.5.3/)** · [中文记录](milestones/2026-12-22-pycson-2.5.3/README.zh-CN.md) · [Reproduce the arithmetic](milestones/2026-12-22-pycson-2.5.3/REPLAY.md)

Two passes over four order books exposed a filtering error. The analyser discarded
31 bids because their buyer identifiers were null. The revised analysis separates a single-item quote
from evidence of distinct buyers. Losing the top Glock bid reversed both paper estimates.
The correction passed offline replay. Live execution remains untested.

## Earlier V-series context

V429 completed the first internal end-to-end review.

V430 introduced a read-only, multi-source local price pipeline.

The earlier V430B work is recorded under `V430B_BUFF_FIRST_LOCAL_SOURCE_SCHEMA_REVIEW_OR_HOLD`.

## Repository Purpose

This repository records selected non-sensitive engineering footprints for PYCSON.

It is not the full source-code repository, not a raw market-data repository, and not a trading-execution repository.

## Safety Policy

- NO AUTO TRADE
- NO AUTO ORDER
- NO BUY_NOW
- NO TRADEUP_NOW
- NO REAL EXECUTION
- NO MARKET FETCH unless explicitly authorized
- NO DATA_BRIDGE write unless gated
- NO UI patch unless staged, reviewed, authorized, accepted, and frozen

Core principle: Paper EV is not executable profit. WATCH / REVIEW is not BUY_NOW.
