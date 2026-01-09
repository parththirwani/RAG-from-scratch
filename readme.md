# Conversational RAG System

A multi-mode Retrieval-Augmented Generation (RAG) system for question answering with conversation history management and adaptive retrieval strategies.

## Overview

This system implements three distinct operational modes for question answering:

- **No-RAG Mode**: Direct language model inference without retrieval
- **RAG Mode**: Retrieval-based augmentation from conversation history
- **Smart Hybrid Mode**: Adaptive strategy selection based on retrieval confidence

Additionally, a comparison mode enables side-by-side evaluation of all three approaches.

## Architecture

The system consists of two primary components:

### SimplifiedConversationalRAG
Interactive chatbot with conversation history tracking and multi-mode operation.

**Key Features:**
- Conversation history storage and retrieval
- Semantic search with recency weighting
- Dynamic response length adjustment based on query type
- Real-time mode switching

**Configuration Parameters:**
- `brief_tokens`: 80 (short factual queries)
- `moderate_tokens`: 150 (standard questions)
- `detailed_tokens`: 250 (explanatory requests)
- `retrieval_top_k`: 3 (retrieved messages)
- `recency_weight`: 0.3 (temporal relevance bonus)
- `confidence_threshold`: 0.3 (minimum similarity score)
- `smart_hybrid_threshold`: 0.5 (strategy selection threshold)

### TestSetPipeline
Evaluation framework for testing against ground truth datasets.

**Capabilities:**
- Ground truth comparison with flexible matching
- Multi-mode performance benchmarking
- Accuracy and latency metrics
- Interactive question selection from test dataset

## Performance Results

### Test Set Evaluation

**Question:** "Which opera was performed first, Thaïs or Euryanthe?"  
**Ground Truth:** Euryanthe

| Mode | Answer | Time | Retrieval Score | Result |
|------|--------|------|-----------------|--------|
| No-RAG | Thaïs was performed first | 12.722s | N/A | WRONG |
| RAG | Euryanthe | 13.679s | 4.979 | CORRECT |
| Smart Hybrid | Euryanthe | 26.346s | 4.979 | CORRECT |

**Retrieved Context:**
1. Score 6.936: "Euryanthe is a German grand, heroic, romantic opera by Carl Maria von Weber, first performed at th..."
2. Score 3.022: "The opera was first performed on 6 August 1765, the day after their wedding, in the court theatre o..."

## Installation

```bash
# Install dependencies
pip install torch transformers sentence-transformers numpy pandas
```

## Usage

### Running Conversational Chat

```python
from rag import SimplifiedConversationalRAG

# Initialize retriever and QA system
# retriever = YourRetriever()
# qa_system = YourQASystem()

config = {
    'brief_tokens': 80,
    'moderate_tokens': 150,
    'detailed_tokens': 250,
    'retrieval_top_k': 3,
    'recency_weight': 0.3,
    'confidence_threshold': 0.3,
    'smart_hybrid_threshold': 0.5
}

pipeline = SimplifiedConversationalRAG(retriever, qa_system, config)
pipeline.run()
```

### Running Test Set Evaluation

```python
from rag import TestSetPipeline

# Load test dataset
# test_df = pd.read_csv('test_data.csv')

testset_pipeline = TestSetPipeline(retriever, qa_system, test_df)
testset_pipeline.run()
```

## Interactive Commands

During chat sessions:
- `exit`, `quit`, `bye`: End session
- `history`: View conversation history
- `clear`: Reset conversation history
- `mode`: Change operational mode
- `stats`: Display conversation statistics

## Dataset Requirements

Test datasets must contain the following columns:
- `id`: Unique question identifier
- `question`: Question text
- `answer`: Ground truth answer

Example:
```csv
id,question,answer
q1,Which opera was performed first?,Euryanthe
q2,What profession did Alan Crosland hold?,Director
```

## Key Observations

1. **RAG Effectiveness**: Retrieval-based approaches demonstrated superior accuracy on knowledge-intensive queries (100% vs 0% accuracy in test case)
2. **Latency Trade-offs**: No-RAG mode offers fastest inference but lower accuracy on factual questions
3. **Smart Hybrid Behavior**: Automatically selects appropriate strategy based on retrieval confidence scores
4. **Conversation Context**: System successfully maintains and retrieves from conversation history with semantic and temporal weighting

## License

MIT License