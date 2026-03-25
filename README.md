# temporal

Temporal is the temporary storage layer.

It is not GraphStore.

This repo exists for transient artifacts such as:

- downloaded files
- temporary files
- raw tool outputs
- pre-ingest assets
- staged artifacts waiting for an agent decision

## Role In The Architecture

Agents and subagents can download supported format files from the internet and
store them here temporarily.

This layer acts as temporary storage before an agent, not a subagent, decides
whether that content should be ingested into GraphStore.

## Responsibilities

- hold short-lived artifacts
- keep raw files out of GraphStore until ingestion is approved
- serve as the staging area between tool execution and cognitive ingestion

## Connected Layers

- `superclaw`
- `graphstore`
- `forge`

## Why It Exists

The architecture separates temporary files from the cognitive substrate so that
not every raw artifact immediately becomes part of the system memory.
