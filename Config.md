## CONFIGURATION.md

````markdown name=CONFIGURATION.md
# ⚙️ Configuration Guide

**Author:** expaathif  
**Last Updated:** 2025-08-22 17:42:39 UTC  
**Version:** 1.0.0

## 📋 Table of Contents

1. [Model Configuration](#model-configuration)
2. [Workflow Settings](#workflow-settings)
3. [Retrieval Configuration](#retrieval-configuration)
4. [Critique Settings](#critique-settings)
5. [Performance Tuning](#performance-tuning)
6. [Advanced Options](#advanced-options)
7. [Environment Variables](#environment-variables)

---

## 🤖 Model Configuration

### Generator Model Settings

```python
# In EfficientGenerator class __init__
class EfficientGenerator:
    def __init__(self, 
                 model_size='small',        # Options: 'small', 'base', 'large'
                 max_tokens=150,            # Maximum tokens to generate
                 temperature=0.7,           # Creativity (0.0-1.0)
                 top_p=0.9,                # Nucleus sampling threshold
                 num_beams=2,              # Beam search width
                 use_fp16=True):           # Half precision for memory saving
```

### Model Size Options

| Model Size | Parameters | Memory Usage | Quality | Speed |
|------------|------------|--------------|---------|-------|
| 'small' | 80M | 1-2 GB | Basic | Fast (5-10s) |
| 'base' | 250M | 3-4 GB | Good | Medium (10-20s) |
| 'large' | 780M | 6-8 GB | Best | Slow (20-30s) |

### Generation Parameters

```python
# Adjust generation quality vs speed
GENERATION_CONFIGS = {
    'fast': {
        'max_tokens': 100,
        'temperature': 0.5,
        'top_p': 0.8,
        'num_beams': 1,
        'do_sample': False
    },
    'balanced': {
        'max_tokens': 150,
        'temperature': 0.7,
        'top_p': 0.9,
        'num_beams': 2,
        'do_sample': True
    },
    'quality': {
        'max_tokens': 256,
        'temperature': 0.8,
        'top_p': 0.95,
        'num_beams': 4,
        'do_sample': True
    }
}

# Usage
generator = EfficientGenerator(model_size='base')
generator.generation_config = GENERATION_CONFIGS['quality']
```

### Embedding Model Settings

```python
# In SimpleRetriever class
class SimpleRetriever:
    def __init__(self,
                 embedding_model='all-MiniLM-L6-v2',  # Model name
                 chunk_size=500,                      # Tokens per chunk
                 overlap=50,                          # Overlap between chunks
                 top_k=3):                           # Documents to retrieve
```

### Embedding Model Options

| Model | Dimensions | Speed | Quality | Memory |
|-------|------------|-------|---------|--------|
| all-MiniLM-L6-v2 | 384 | Fast | Good | 90 MB |
| all-mpnet-base-v2 | 768 | Medium | Better | 420 MB |
| allenai/scibert_scivocab_uncased | 768 | Slow | Best for scientific | 440 MB |

## 🔄 Workflow Settings

### Main Workflow Configuration

```python
# Complete workflow configuration
WORKFLOW_CONFIG = {
    # Model settings
    'model_size': 'base',              # 'small', 'base', 'large'
    'use_advanced_critic': True,       # Enable NLI critic (GPU required)
    
    # Iteration settings
    'max_iterations': 3,               # Maximum refinement iterations
    'confidence_threshold': 0.75,      # Stop when confidence reached
    'early_stopping': True,            # Stop if no improvement
    
    # Paper search
    'max_papers': 5,                   # Papers to retrieve from arXiv
    'paper_cache_ttl': 86400,         # Cache duration in seconds
    
    # Performance
    'enable_caching': True,            # Cache embeddings and papers
    'parallel_loading': True,          # Load papers in parallel
    'batch_size': 32,                 # Batch size for embeddings
    
    # Memory management
    'cleanup_after_iteration': True,   # Clear GPU memory
    'max_context_length': 2048,       # Maximum context tokens
}

# Usage
workflow = ResearchWorkflow(**WORKFLOW_CONFIG)
```

### Iteration Control

```python
# Adaptive iteration settings
ITERATION_STRATEGIES = {
    'aggressive': {
        'max_iterations': 5,
        'confidence_threshold': 0.85,
        'min_improvement': 0.05,      # Minimum score improvement
        'patience': 2                  # Iterations without improvement
    },
    'balanced': {
        'max_iterations': 3,
        'confidence_threshold': 0.75,
        'min_improvement': 0.03,
        'patience': 1
    },
    'fast': {
        'max_iterations': 1,
        'confidence_threshold': 0.65,
        'min_improvement': 0.0,
        'patience': 0
    }
}
```

## 🔍 Retrieval Configuration

### Document Processing

```python
# Chunking configuration
CHUNKING_CONFIG = {
    'method': 'sliding_window',        # 'sliding_window', 'sentence', 'paragraph'
    'chunk_size': 500,                 # Tokens per chunk
    'overlap': 100,                    # Overlap tokens
    'min_chunk_size': 50,              # Minimum chunk size
    'max_chunks_per_doc': 10,          # Limit chunks per document
    'preserve_sentences': True,        # Don't break sentences
}

# Vector search configuration
SEARCH_CONFIG = {
    'index_type': 'flat',              # 'flat', 'ivf', 'hnsw'
    'metric': 'cosine',                # 'cosine', 'euclidean', 'inner_product'
    'top_k': 5,                        # Documents to retrieve
    'rerank': True,                    # Rerank results
    'diversity_penalty': 0.1,          # Penalize similar results
}
```

### arXiv Search Settings

```python
# Paper search configuration
ARXIV_CONFIG = {
    'max_results': 5,                  # Maximum papers to retrieve
    'sort_by': 'relevance',            # 'relevance', 'lastUpdatedDate', 'submittedDate'
    'categories': [                    # Limit to specific categories
        'cs.AI',                       # Artificial Intelligence
        'cs.LG',                       # Machine Learning
        'cs.CL',                       # Computation and Language
        'cs.CV',                       # Computer Vision
    ],
    'date_filter': None,               # Optional: ('2024-01-01', '2025-12-31')
    'abstract_only': False,            # Use only abstracts (faster)
}
```

## 🎯 Critique Settings

### Simple Critic Configuration

```python
# Heuristic-based critic settings
SIMPLE_CRITIC_CONFIG = {
    'min_answer_length': 20,          # Minimum words
    'max_answer_length': 200,         # Maximum words
    'relevance_threshold': 0.5,       # Minimum relevance score
    'grounding_threshold': 0.4,       # Minimum context grounding
    'keyword_coverage': 0.5,          # Query keyword coverage
}
```

### Advanced NLI Critic Configuration

```python
# NLI-based critic settings
NLI_CRITIC_CONFIG = {
    'nli_model': 'cross-encoder/nli-MiniLM2-L6-H768',
    'entailment_threshold': 0.7,      # Minimum entailment score
    'contradiction_threshold': 0.3,    # Maximum contradiction allowed
    'max_claims_to_check': 5,         # Claims to verify
    'check_coherence': True,           # Check logical flow
    'coherence_threshold': 0.3,       # Minimum coherence score
}
```

### Critique Weights

```python
# Weight different aspects of critique
CRITIQUE_WEIGHTS = {
    'factual_accuracy': 0.4,          # Most important
    'relevance': 0.3,                 # Query relevance
    'completeness': 0.2,              # Answer completeness
    'coherence': 0.1,                 # Logical flow
}

# Custom scoring function
def custom_score(scores: Dict) -> float:
    weighted_sum = sum(
        scores.get(aspect, 0) * weight 
        for aspect, weight in CRITIQUE_WEIGHTS.items()
    )
    return weighted_sum
```

## ⚡ Performance Tuning

### GPU Optimization

```python
# GPU settings for different hardware
GPU_CONFIGS = {
    'T4': {  # Kaggle free tier
        'model_size': 'small',
        'batch_size': 16,
        'use_fp16': True,
        'gradient_checkpointing': False,
        'max_length': 512,
    },
    'P100': {  # Kaggle GPU+
        'model_size': 'base',
        'batch_size': 32,
        'use_fp16': True,
        'gradient_checkpointing': False,
        'max_length': 1024,
    },
    'V100': {  # High-end
        'model_size': 'large',
        'batch_size': 64,
        'use_fp16': True,
        'gradient_checkpointing': True,
        'max_length': 2048,
    },
    'CPU': {  # No GPU
        'model_size': 'small',
        'batch_size': 8,
        'use_fp16': False,
        'gradient_checkpointing': False,
        'max_length': 256,
    }
}

# Auto-detect and configure
def auto_configure():
    if torch.cuda.is_available():
        gpu_name = torch.cuda.get_device_name(0)
        if 'T4' in gpu_name:
            return GPU_CONFIGS['T4']
        elif 'P100' in gpu_name:
            return GPU_CONFIGS['P100']
        elif 'V100' in gpu_name:
            return GPU_CONFIGS['V100']
        else:
            return GPU_CONFIGS['T4']  # Default GPU config
    return GPU_CONFIGS['CPU']
```

### Memory Management

```python
# Memory optimization settings
MEMORY_CONFIG = {
    'max_cache_size_gb': 5,           # Maximum cache size
    'cleanup_frequency': 1,           # Cleanup every N iterations
    'offload_to_cpu': False,          # Offload unused models
    'use_gradient_checkpointing': False,  # Trade compute for memory
    'clear_cache_on_error': True,     # Clear on OOM
}

# Memory-efficient processing
def process_with_memory_limit(queries, memory_limit_gb=8):
    for query in queries:
        # Check memory before processing
        if torch.cuda.is_available():
            current_memory = torch.cuda.memory_allocated() / 1e9
            if current_memory > memory_limit_gb:
                cleanup_memory()
        
        # Process query
        result = workflow.run_workflow(query)
        
        # Cleanup after each query
        cleanup_memory()
        
        yield result
```

## 🔧 Advanced Options

### Custom Refinement Strategies

```python
# Define custom refinement templates
CUSTOM_REFINEMENT_TEMPLATES = {
    'scientific': """
        Previous answer: {previous_answer}
        
        Please provide a more scientific and rigorous answer that:
        1. Uses precise technical terminology
        2. Cites specific mechanisms or principles
        3. Includes quantitative information where possible
        4. Addresses limitations and edge cases
        
        Question: {query}
    """,
    
    'simplified': """
        Previous answer: {previous_answer}
        
        Please simplify this answer for a general audience:
        1. Use everyday language
        2. Provide analogies or examples
        3. Avoid technical jargon
        4. Keep it concise and clear
        
        Question: {query}
    """,
    
    'comprehensive': """
        Previous answer: {previous_answer}
        
        Expand this answer to be more comprehensive:
        1. Include historical context
        2. Discuss multiple perspectives
        3. Add recent developments
        4. Provide future implications
        
        Question: {query}
    """
}

# Use custom template
workflow.refinement_strategy.templates = CUSTOM_REFINEMENT_TEMPLATES
workflow.refinement_style = 'scientific'  # Choose style
```

### Logging Configuration

```python
# Detailed logging setup
import logging

LOGGING_CONFIG = {
    'level': logging.INFO,            # DEBUG, INFO, WARNING, ERROR
    'format': '%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    'handlers': [
        {
            'type': 'console',
            'level': logging.INFO,
        },
        {
            'type': 'file',
            'filename': 'research_agent.log',
            'level': logging.DEBUG,
        }
    ],
    'log_iterations': True,           # Log each iteration
    'log_scores': True,               # Log confidence scores
    'log_papers': True,               # Log paper retrieval
    'log_memory': True,               # Log memory usage
}

# Setup logging
logging.basicConfig(**LOGGING_CONFIG)
```

### Export Settings

```python
# Export configuration
EXPORT_CONFIG = {
    'formats': ['json', 'markdown', 'csv'],  # Export formats
    'include_metadata': True,         # Include timestamp, config, etc.
    'include_history': True,          # Include iteration history
    'compress': False,                # Compress large exports
    'timestamp_format': '%Y%m%d_%H%M%S',
    'output_dir': '/kaggle/working/outputs',
}
```

## 🌍 Environment Variables

```bash
# Set environment variables for configuration
export RESEARCH_AGENT_MODEL_SIZE="base"
export RESEARCH_AGENT_MAX_ITERATIONS="3"
export RESEARCH_AGENT_CONFIDENCE_THRESHOLD="0.75"
export RESEARCH_AGENT_USE_GPU="true"
export RESEARCH_AGENT_CACHE_DIR="/kaggle/working/cache"
export RESEARCH_AGENT_LOG_LEVEL="INFO"
export HUGGINGFACE_TOKEN="your_token_here"  # For gated models
```

### Python Environment Variable Usage

```python
import os

# Read configuration from environment
CONFIG = {
    'model_size': os.getenv('RESEARCH_AGENT_MODEL_SIZE', 'small'),
    'max_iterations': int(os.getenv('RESEARCH_AGENT_MAX_ITERATIONS', '3')),
    'confidence_threshold': float(os.getenv('RESEARCH_AGENT_CONFIDENCE_THRESHOLD', '0.75')),
    'use_gpu': os.getenv('RESEARCH_AGENT_USE_GPU', 'true').lower() == 'true',
    'cache_dir': os.getenv('RESEARCH_AGENT_CACHE_DIR', './cache'),
}

# Initialize with environment config
workflow = ResearchWorkflow(**CONFIG)
```

## 📊 Configuration Examples

### Example 1: Fast Processing for Simple Queries

```python
fast_config = {
    'model_size': 'small',
    'max_iterations': 1,
    'confidence_threshold': 0.65,
    'max_papers': 2,
    'use_advanced_critic': False,
    'chunk_size': 300,
    'top_k': 2,
}

workflow = ResearchWorkflow(**fast_config)
result = workflow.run_workflow("What is machine learning?")
```

### Example 2: High-Quality Research Mode

```python
quality_config = {
    'model_size': 'base',
    'max_iterations': 5,
    'confidence_threshold': 0.85,
    'max_papers': 10,
    'use_advanced_critic': True,
    'chunk_size': 600,
    'top_k': 5,
    'num_beams': 4,
    'temperature': 0.6,
}

workflow = ResearchWorkflow(**quality_config)
result = workflow.run_workflow("Latest breakthroughs in quantum computing?")
```

### Example 3: Memory-Constrained Environment

```python
low_memory_config = {
    'model_size': 'small',
    'use_fp16': True,
    'batch_size': 8,
    'max_context_length': 512,
    'cleanup_after_iteration': True,
    'max_chunks_per_doc': 5,
    'gradient_checkpointing': True,
}

workflow = ResearchWorkflow(**low_memory_config)
```

### Example 4: Batch Processing Configuration

```python
batch_config = {
    'model_size': 'base',
    'parallel_loading': True,
    'batch_size': 32,
    'enable_caching': True,
    'cache_ttl': 3600,
    'max_concurrent_queries': 5,
}

# Process multiple queries efficiently
queries = ["Query 1", "Query 2", "Query 3"]
results = []

workflow = ResearchWorkflow(**batch_config)
for query in queries:
    result = workflow.run_workflow(query)
    results.append(result)
    cleanup_memory()  # Clean between queries
```

## 🎯 Optimization Tips

- **For Speed**: Use smaller models, reduce iterations, enable caching
- **For Quality**: Use larger models, increase iterations, enable NLI critic
- **For Memory**: Use fp16, reduce batch size, enable cleanup
- **For GPU**: Adjust batch size based on GPU memory, use gradient checkpointing
- **For CPU**: Use small model, reduce max_length, disable advanced features

## 📝 Configuration Validation

```python
def validate_config(config: Dict) -> bool:
    """Validate configuration settings"""
    
    # Check model size
    assert config['model_size'] in ['small', 'base', 'large'], \
        "Invalid model size"
    
    # Check iterations
    assert 1 <= config['max_iterations'] <= 10, \
        "Iterations must be between 1 and 10"
    
    # Check confidence threshold
    assert 0.0 <= config['confidence_threshold'] <= 1.0, \
        "Confidence threshold must be between 0 and 1"
    
    # Check GPU requirements
    if config['use_advanced_critic'] and not torch.cuda.is_available():
        print("Warning: Advanced critic requires GPU, falling back to simple")
        config['use_advanced_critic'] = False
    
    # Check memory requirements
    if config['model_size'] == 'large' and not torch.cuda.is_available():
        print("Warning: Large model requires GPU, falling back to base")
        config['model_size'] = 'base'
    
    return True

# Use validation
config = {...}
if validate_config(config):
    workflow = ResearchWorkflow(**config)
```

---

**Configuration Guide Version:** 1.0.0  
**Last Updated:** 2025-08-22 17:42:39 UTC  
**Author:** aathifpm

For more information or support, refer to the main README.md or submit an issue.
````

