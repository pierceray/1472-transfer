# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single-file static HTML tool for evaluating Whiteout Survival state transfer candidates. No build system, no dependencies, no server — just `index.html`.

**Source of truth: `https://claude.ai/artifact/1QAWDKWV9BThPTdGBpgkzo`** — this is the living document. `index.html` is an export of it. When data changes, update the artifact first and re-export to `index.html`.

## Architecture

Everything lives in `index.html`:

- **Ranking section** — ordered list with weighted composite scores per state (out of 5)
- **Ratings table** — per-criterion scores for each candidate state (1–5 scale, `–` for unrated)
- **Criteria Guide** — description and scoring scale for each criterion

The score bar widths (`<i style="width:X%">`) are manually set to match the composite score percentage (score / 5 × 100).

## Scoring

Composite score = sum of (criterion score × weight). Weights are listed in the table headers and Criteria Guide as percentages. An unrated criterion (`–`) counts as 0. "Incomplete" states have fewer than 12 rated criteria.

To update scores or add a state, edit the table cells and recalculate the composite score and bar width by hand — there is no JavaScript doing this automatically.

## Editing

Open `index.html` directly in a browser to preview. No build step needed.
