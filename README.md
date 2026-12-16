# mongodb-remove-duplicates

## Background

While working on a healthcare SaaS platform, a defect in the data sync layer caused duplicate records to flood a downstream module. This led to redundant workflow executions and inaccurate reports.

The root cause was identified and fixed in the sync layer and downstream module to prevent recurrence. To undo the data damage already spread across the collection, MongoDB cleanup scripts were developed, validated across staging environments, and then executed in production by the DevOps team.

This repository contains the two approaches used to identify and remove duplicate documents in a MongoDB collection.

---

## Methods

### Method 1 — Unique Index + Data Migration
Find duplicate documents in the existing collection, then migrate clean (deduplicated) data into a new collection with a unique index enforced. The index prevents the same duplicates from occurring again.

**Steps:**
1. Use an aggregation pipeline to identify duplicate documents grouped by the unique key fields.
2. Create a unique index on the target collection.
3. Migrate the deduplicated data across.

### Method 2 — Find and Delete Duplicates In-Place
Identify duplicate groups in the same collection and delete all but one document per group, without migrating to a new collection.

**Steps:**
1. Use an aggregation pipeline to group by the unique key fields and collect all `_id` values per group.
2. For each group with more than one document, retain one `_id` and delete the rest.

---

## Files

- `db-queries.js` — MongoDB scripts for both methods
- `sample-data-generator.py` — Generates sample data for local testing
- `generated_sample_data.json` — Sample dataset used during development

---

## Usage

Run the scripts using the MongoDB shell (`mongosh`) or any MongoDB client. Update the collection names and field names in `db-queries.js` to match your schema before running.

Always test in a non-production environment first and take a backup before executing in production.
