# Sports Activity Data Valorization Pipeline

A sole-engineer-owned ETL system that transforms raw fitness-activity
exports into business-usable insight, across two production tracks and
one exploratory research branch.

## Overview

As the only engineer at a sports-tech startup, I designed and built an
end-to-end ETL pipeline that turns raw, multi-cohort fitness-activity
Excel exports into two decision-ready outputs: cross-cohort participation
analytics for internal program-ops review, and individual longitudinal
health-outcome reports for an end-user-facing product concept. I owned the
full lifecycle — translating a vague business need into a concrete pipeline,
designing a versioned data-quality correction layer, and making the
suspend-vs-patch judgment calls a non-specialist needs to trust the output.

## Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the full system design,
architecture diagram, and the technical decisions and trade-offs behind it.

## Status

Documentation-first. Rewritten, de-identified example code (`src/`) is
planned and will be added incrementally.