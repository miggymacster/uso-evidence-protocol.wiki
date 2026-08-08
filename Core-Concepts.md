# Core Concepts

This page explains the conceptual structure behind the **USO Evidence Protocol**.

It is explanatory and non-normative.

If anything on this page conflicts with the tagged specification, the tagged specification controls.

> **Governing principle: No conclusion may outrun its evidence.**

## Why USO Separates Evidence Stages

AI-search reporting often compresses multiple stages of system behavior into one score.

That creates a basic evidence problem.

A system can:

- retrieve a source without citing it;
- cite a source without mentioning the brand;
- mention a brand without including it as a legitimate option;
- include a brand without recommending it;
- recommend a brand while making inaccurate claims;
- recommend a brand without producing any measurable business outcome.

USO treats these as different events because they answer different questions.

## The Core Evidence Chain

USO separates the following stages:

```text
Retrieval
   ↓
Citation
   ↓
Mention
   ↓
Inclusion
   ↓
Recommendation
   ↓
Business Outcome