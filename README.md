---
license: mit
task_categories:
  - text-generation
language:
  - en
tags:
  - diagram-generation
  - drawio
  - xml
  - code-generation
  - architecture-diagrams
size_categories:
  - n<1K
dataset_info:
  features:
  - name: messages
    list:
    - name: content
      dtype: string
    - name: role
      dtype: string
  splits:
  - name: train
    num_bytes: 9584279
    num_examples: 562
  - name: validation
    num_bytes: 1023569
    num_examples: 63
  download_size: 5909196
  dataset_size: 10607848
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
  - split: validation
    path: data/validation-*
---

# Draw.io XML Instruction Dataset

A dataset containing natural language instructions paired with their corresponding draw.io XML diagram representations. This dataset enables the generation of professional diagrams from text descriptions.

## Dataset Description

This dataset maps human-readable instructions to valid draw.io XML files. The diagrams cover a wide variety of types including:

- **Cloud Architecture** (AWS, Azure, GCP)
- **Flowcharts & Process Diagrams**
- **Network Topologies**
- **Electroninc Diagrams**
- **UML Diagrams** (Class, Sequence, Activity)
- **Mind Maps & Concept Maps**
- **BPMN & Workflow Diagrams**
- **Entity Relationship Diagrams**
- **Org Charts & Hierarchies**
- **Infographics & Timelines**

## Dataset Structure

```
DatasetDict({
    train: Dataset({
        features: ['messages'],
        num_rows: ~560
    }),
    validation: Dataset({
        features: ['messages'],
        num_rows: ~62
    })
})
```

### Data Fields

Each record contains a `messages` field with the following structure:

| Field | Description |
|-------|-------------|
| `messages[0]` | System prompt (role: system) |
| `messages[1]` | User instruction describing the diagram (role: user) |
| `messages[2]` | Complete draw.io XML output (role: assistant) |

### Example Record

```json
{
  "messages": [
    {
      "role": "system",
      "content": "You are a diagram generation assistant. Given a user's description, generate valid draw.io XML that represents the requested diagram. Output only the XML, no explanations."
    },
    {
      "role": "user",
      "content": "Create a flowchart showing a decision tree with a start node, two condition checks, and four possible outcome processes."
    },
    {
      "role": "assistant",
      "content": "<mxfile>...</mxfile>"
    }
  ]
}
```

## Usage

### Loading the Dataset

```python
from datasets import load_dataset

# Load the full dataset
dataset = load_dataset("ashutosh2211/drawio_xml_instruction")

# Access splits
train_data = dataset["train"]
val_data = dataset["validation"]

# View a sample
print(train_data[0]["messages"][1]["content"])  # User instruction
print(train_data[0]["messages"][2]["content"])  # XML output
```

### Iterating Through Records

```python
for record in dataset["train"]:
    instruction = record["messages"][1]["content"]
    xml_output = record["messages"][2]["content"]
    print(f"Instruction: {instruction[:100]}...")
```

### Filtering by Diagram Type

```python
# Find AWS-related diagrams
aws_diagrams = dataset["train"].filter(
    lambda x: "aws" in x["messages"][1]["content"].lower()
)
```

### Converting to Other Formats

```python
import pandas as pd

# Convert to DataFrame
df = pd.DataFrame({
    "instruction": [r["messages"][1]["content"] for r in dataset["train"]],
    "xml": [r["messages"][2]["content"] for r in dataset["train"]]
})

# Save as CSV
df.to_csv("drawio_dataset.csv", index=False)

# Save as JSONL
dataset["train"].to_json("train.jsonl", orient="records", lines=True)
```

## Contributing

We welcome contributions to expand and improve this dataset!

### How to Contribute

1. **Fork** this dataset repository on Hugging Face
2. **Clone** your fork locally:
   ```bash
   git clone https://huggingface.co/datasets/YOUR_USERNAME/drawio_xml_instruction
   ```
3. **Add new samples** following the existing format
4. **Submit a Pull Request** with your additions

### Adding New Diagrams

When contributing new samples, ensure:

- Instructions are clear, natural language requests (as a user would ask)
- XML is valid and renders correctly in draw.io
- Diagrams are diverse (different types, complexities, domains)
- No proprietary or sensitive information is included

### Validating Your XML

You can validate XML by importing into [draw.io](https://app.diagrams.net/):

1. Open draw.io
2. File → Import From → Text
3. Paste your XML
4. Verify it renders correctly

## Dataset Statistics

| Metric | Value |
|--------|-------|
| Total Samples | ~620 |
| Train Split | 90% |
| Validation Split | 10% |
| Diagram Types | 20+ |
| Avg. XML Length | ~3KB |

## Source

Diagrams sourced from the official [draw.io examples repository](https://github.com/jgraph/drawio-diagrams) and processed with instruction generation.

## License

This dataset is released under the MIT License.

## Citation

```bibtex
@dataset{drawio_xml_instruction,
  author = {Ashutosh},
  title = {Draw.io XML Instruction Dataset},
  year = {2025},
  publisher = {Hugging Face},
  url = {https://huggingface.co/datasets/ashutosh2211/drawio_xml_instruction}
}
```

## Contact

For questions, issues, or suggestions, please open an issue on the dataset repository.

