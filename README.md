## Problem Statement

SNH-AI-03 — MemoryMesh: Conflict-Aware Long-Term AI Memory.

# MemoryMesh 
### Conflict-Aware Long-Term AI Memory System

**Hackathon Problem ID:** SNH-AI-03

MemoryMesh is an AI memory management system that intelligently handles changing, duplicate, and contradictory information.

Unlike traditional memory systems that simply store and retrieve information, MemoryMesh evaluates incoming memories and decides whether they should be added, replaced, modified, preserved alongside existing information, identified as duplicates, or rejected.

## Key Features

- Conflict detection and resolution
- Six memory decisions: ADD, REPLACE, MODIFY, COEXIST, DUPLICATE, REJECT
- Temporal validity and historical memory preservation
- Source provenance and confidence-based trust evaluation
- Context-aware memory handling
- Vector similarity search using FAISS
- Knowledge graph relationships using NetworkX

## Architecture

1. Memory input
2. Conflict detection
3. Trust evaluation
4. Conflict resolution
5. Temporal memory management
6. Vector memory and semantic retrieval
7. Knowledge graph relationship management

## Technology Stack

- Python
- Google Colab
- Pandas
- Sentence Transformers
- FAISS
- NetworkX

## Example

A server initially uses Python 3.10.

Later, the system receives more trustworthy information that the server now uses Python 3.12.

MemoryMesh selects REPLACE:

- Python 3.10 is preserved as historical information.
- Python 3.12 becomes the active memory.
- The graph records CONFLICTS_WITH and SUPERSEDES relationships.

## Integration Testing

The following decisions have been tested successfully:

| Decision | Status |
|---|---|
| ADD | Passed |
| REPLACE | Passed |
| MODIFY | Passed |
| COEXIST | Passed |
| DUPLICATE | Passed |
| REJECT | Passed |

DataFrame, embedding, and FAISS alignment checks also passed.

## Run the Project

1. Clone this repository.
2. Install the dependencies from `requirements.txt`.
3. Open `MemoryMesh.ipynb` in Google Colab or Jupyter Notebook.
4. Run the notebook cells in order.

## Current Status

Hackathon prototype. Further testing is needed for large-scale datasets, persistence, and retrieval edge cases.

