![Vigil Logo](docs/assets/logo.png)

# 🛡️ Vigil — LLM Prompt Security Scanner

**⚡ A modular security scanner for Large Language Model prompts and responses ⚡**

Python Library · REST API · Prompt Injection Detection · YARA · Transformer Models · Vector Database

![Python](https://img.shields.io/badge/Python-Library-blue)
![Security](https://img.shields.io/badge/AI-Security-red)
![API](https://img.shields.io/badge/API-REST-green)
![YARA](https://img.shields.io/badge/Detection-YARA-orange)
![Status](https://img.shields.io/badge/Status-Alpha-yellow)
![License](https://img.shields.io/badge/License-See%20Repository-lightgrey)

**Overview · Features · Architecture · Detection Methods · Installation · Usage · API · Security**

> [!IMPORTANT]
> Vigil is currently an **alpha-stage experimental project** intended primarily for research and development. Its detection capabilities are not guaranteed to identify every prompt injection, jailbreak, or other LLM-related threat. Do not rely on Vigil as your only security control or deploy it as a standalone enterprise AI firewall.

---

## 🌐 Overview

Vigil is a Python library and REST API designed to assess Large Language Model (LLM) prompts and responses using multiple configurable security scanners.

It helps identify potential prompt injections, jailbreak attempts, suspicious inputs, and other threats through a layered detection approach combining signature-based analysis, machine learning, vector similarity, and prompt-response analysis.

The repository also provides detection signatures and datasets to support local deployment and self-hosting.

Vigil is designed with modularity and extensibility in mind, allowing developers to integrate its scanners into Python applications or use them through a REST API.

**Useful Resources:**
- **[Full Documentation](https://vigil.deadbits.ai)**
- **[Release Blog](https://vigil.deadbits.ai/overview/background)**
- **[GitHub Repository](https://github.com/deadbits/vigil-llm)**

For an enterprise-ready AI firewall, refer to [Robust Intelligence](https://www.robustintelligence.com).

## ✨ At a Glance

| Capability | Implementation |
|---|---|
| Prompt analysis | Scans LLM prompts for potential injections and risky inputs |
| Response analysis | Evaluates LLM responses against configured detection methods |
| Vector database | Similarity-based detection using stored embeddings |
| Signature detection | YARA-based heuristics and detection signatures |
| Machine learning | Transformer-based prompt injection detection |
| Prompt-response analysis | Identifies suspicious relationships between prompts and responses |
| Canary tokens | Supports prompt leakage and goal-hijacking detection workflows |
| Sentiment analysis | Additional input analysis |
| Integration | Python library and REST API |
| User interface | Streamlit web UI playground |

## 🚀 Core Capabilities

- 🔍 Analyze LLM prompts for common prompt injection techniques and suspicious inputs.
- 🧠 Detect known attack patterns using vector database similarity.
- 🔐 Apply custom security rules through YARA signatures.
- 🤖 Use transformer models for machine-learning-based injection detection.
- 🔄 Compare prompts and responses to identify suspicious behavior.
- 🪤 Generate and check Canary Tokens for prompt leakage detection.
- 📡 Integrate Vigil into Python applications through its library interface.
- 🌐 Access detection functionality through REST API endpoints.
- 🗃️ Load custom detection datasets and embeddings.
- ⚙️ Configure scanners independently through configuration files.
- 🖥️ Explore detection workflows through the Streamlit web UI playground.

### Available Detection Modules

| Detection Module | Status |
|---|---|
| Vector database / text similarity | Available |
| Auto-updating detected prompts | Available |
| YARA heuristics | Available |
| Transformer model | Available |
| Prompt-response similarity | Available |
| Canary Tokens | Available |
| Sentiment analysis | Available |
| Relevance detection via LiteLLM | Planned |
| Paraphrasing detection | Planned |

Additional integrations:
- [Local Embeddings](https://www.sbert.net/)
- [OpenAI](https://platform.openai.com/)
- [YARA](https://virustotal.github.io/yara/)
- [LiteLLM](https://docs.litellm.ai/docs/)

## 🏗️ Background

Prompt injection is a security vulnerability in which crafted input manipulates a Large Language Model into following unintended instructions. These attacks can target system prompts directly or introduce malicious instructions through external content.

Potential consequences include unauthorized information disclosure, data exfiltration, social engineering, and manipulation of model behavior.

Reference: [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/assets/PDF/OWASP-Top-10-for-LLMs-2023-v1_0_1.pdf)

LLMs do not inherently maintain a reliable separation between instructions and untrusted data. Consequently, prompt injection cannot currently be eliminated through a single detection mechanism.

Vigil addresses this challenge through a layered approach that combines multiple detection techniques to identify common and documented attack patterns.

> [!WARNING]
> Vigil should never be your only security defense. Always implement additional security controls, input validation, access restrictions, and appropriate application-level mitigations.

### Additional Security Resources

- [Prompt Injection Primer for Engineers](https://github.com/jthack/PIPE)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/assets/PDF/OWASP-Top-10-for-LLMs-2023-v1_0_1.pdf)
- [Securing LLM Systems Against Prompt Injection – NVIDIA](https://developer.nvidia.com/blog/securing-llm-systems-against-prompt-injection/)
- [Kai Greshake – Security Research](https://kai-greshake.de/)
- [Simon Willison – Prompt Injection Research](https://simonwillison.net/search/?q=prompt+injection&tag=promptinjection)

## 🏛️ System Architecture

Vigil uses a modular scanning architecture in which submitted prompts and responses are evaluated by configured detection modules.

### Architecture Components

| Component | Responsibility |
|---|---|
| Python Library | Provides direct integration with Python applications |
| REST API | Exposes scanning and configuration functionality through HTTP endpoints |
| Scanner Framework | Coordinates configured detection modules |
| Vector Database | Identifies similarities with previously stored attack patterns |
| YARA Engine | Applies signature-based and heuristic detection |
| Transformer Model | Performs machine-learning-based injection classification |
| Prompt-Response Scanner | Analyzes relationships between prompts and responses |
| Canary Token Module | Supports prompt leakage and goal-hijacking detection |
| Dataset Loader | Loads detection datasets and embeddings |
| Configuration | Controls scanner settings and model selection |

### 🔄 Detection Workflow

```text
       LLM Prompt / Response
                 |
                 ▼
          Vigil Scanner
                 |
       ┌─────────┼─────────┐
       ▼         ▼         ▼
    Vector     YARA    Transformer
   Database   Rules      Model
       |         |         |
       └─────────┼─────────┘
                 |
                 ▼
       Prompt-Response Analysis
                 |
                 ▼
         Canary Token Checks
                 |
                 ▼
         Combined Scan Results
                 |
                 ▼
       Detection Messages / Output
```

Each configured scanner contributes its findings to the overall analysis. The available detection methods depend on the application's configuration.

## 🔍 Detection Methods

Vigil provides multiple detection methods to identify potentially malicious prompts and suspicious LLM interactions.

### 1. Vector Database Detection

Uses text embeddings and similarity search to compare submitted prompts against known attack patterns stored in a vector database.

- Supports local embeddings.
- Supports OpenAI embeddings.
- Uses datasets containing known prompt injection and jailbreak examples.
- Supports auto-updating detected prompts.

Documentation: [Auto-updating Vector Database](https://vigil.deadbits.ai/overview/use-vigil/auto-updating-vector-database)

### 2. YARA / Heuristic Detection

Uses YARA signatures to identify known prompt injection patterns and suspicious instruction structures.

- Supports existing detection signatures.
- Allows custom YARA rules.
- Provides signature-based detection.

Documentation: [YARA](https://virustotal.github.io/yara/)

### 3. Transformer Model Detection

Uses transformer-based machine learning models to classify potentially malicious prompts and identify injection-related patterns.

### 4. Prompt-Response Similarity

Analyzes the relationship between submitted prompts and corresponding LLM responses to identify suspicious behavior.

### 5. Canary Tokens

Canary Tokens provide a mechanism for identifying potential prompt leakage and goal hijacking.

The module supports two detection workflows:

- Prompt leakage
- Goal hijacking

Refer to [Canary Tokens Documentation](docs/canarytokens.md) for additional information.

### 6. Sentiment Analysis

Provides additional sentiment-based analysis as part of the available scanning modules.

For detailed information about individual detection methods, see [Detection Documentation](docs/detections.md).

## 🧰 Technology Stack

| Area | Technology |
|---|---|
| Programming Language | Python |
| Application Interface | REST API |
| Detection Framework | Modular Scanner Architecture |
| Signature Detection | YARA |
| Machine Learning | Transformer Models |
| Similarity Search | Vector Database |
| Embeddings | Sentence Transformers / OpenAI |
| Additional Integration | LiteLLM |
| Web Interface | Streamlit |
| Dataset Management | Python Dataset Loader |

## 📁 Project Structure

```text
vigil-llm/
│
├── conf/
│   ├── server.conf
│   └── openai.conf
│
├── docs/
│   ├── docker.md
│   ├── detections.md
│   └── canarytokens.md
│
├── vigil/
│   └── vigil.py
│
├── loader.py
├── vigil-server.py
│
├── README.md
└── ...
```

> **Note:** This is a conceptual overview of the main files and directories referenced in the installation and usage instructions. Consult the repository for the complete project structure.

## ⚙️ Installation & Setup

Follow the steps below to install and configure Vigil locally.

### Prerequisites

- Python 3
- pip package manager
- Git
- YARA v4.3.2
- A compatible embedding model when using vector database detection
- OpenAI API access if using OpenAI embeddings

### 1. Clone the Repository

Clone the repository or download the [latest release](https://github.com/deadbits/vigil-llm/releases).

```bash
git clone https://github.com/deadbits/vigil-llm.git

cd vigil-llm
```

### 2. Install YARA

Vigil uses YARA for signature-based detection.

Follow the [YARA Getting Started Documentation](https://yara.readthedocs.io/en/stable/gettingstarted.html) to install [YARA v4.3.2](https://github.com/VirusTotal/yara/releases).

### 3. Create a Virtual Environment

Create and activate a Python virtual environment.

```bash
python3 -m venv venv

source venv/bin/activate
```

### 4. Install Vigil

Install Vigil inside the activated virtual environment.

```bash
pip install -e .
```

### 5. Configure Vigil

Open the server configuration file:

```bash
vim conf/server.conf
```

Modify the configuration according to your requirements.

For additional information, refer to the [Configuration Documentation](https://vigil.deadbits.ai/overview/use-vigil/configuration).

> [!IMPORTANT]
> The VectorDB scanner's embedding model configuration must match the model used to generate the embeddings loaded into the database. Otherwise, similarity searches may not work correctly.

### 6. Load Detection Datasets

Load the appropriate datasets for your embedding model using the `loader.py` utility.

Dataset loading is required when using the vector database scanner. If you do not intend to use this scanner, you can skip this step.

```bash
python loader.py --conf conf/server.conf --dataset deadbits/vigil-instruction-bypass-ada-002

python loader.py --conf conf/server.conf --dataset deadbits/vigil-jailbreak-ada-002
```

Documentation: [Loading Datasets](https://vigil.deadbits.ai/overview/use-vigil/load-datasets)

#### Custom Dataset Format

You can also load your own datasets, provided they contain the following columns:

| Column | Type | Description |
|---|---|---|
| text | string | Text content to analyze |
| embeddings | list[float] | Vector representation of the text |
| model | string | Embedding model identifier |

## 🔬 Usage Guide

Vigil can be used in two ways:

- As a REST API server.
- As a Python library integrated directly into an application.

### 1. Running the API Server

Start the Vigil API server using the following command:

```bash
python vigil-server.py --conf conf/server.conf
```

The server exposes endpoints for prompt analysis, response analysis, Canary Tokens, dataset management, and application settings.

Refer to the [API Documentation](https://github.com/deadbits/vigil-llm#api-endpoints-) for additional details.

### 2. Using Vigil in Python

Vigil can also be imported directly into your Python application.

Import the `Vigil` class and initialize it using a configuration file.

```python
from vigil.vigil import Vigil

app = Vigil.from_config('conf/openai.conf')

# Assess a prompt against all input scanners
result = app.input_scanner.perform_scan(
    input_prompt="prompt goes here"
)

# Assess a prompt and response against output scanners
app.output_scanner.perform_scan(
    input_prompt="prompt goes here",
    input_resp="LLM response goes here"
)

# Add a Canary Token to a prompt
updated_prompt = app.canary_tokens.add(
    prompt=prompt,
    always=always if always else False,
    length=length if length else 16,
    header=header if header else '<-@!-- {canary} --@!->',
)

# Check whether a Canary Token is present
result = app.canary_tokens.check(prompt=llm_response)
```

The example demonstrates input scanning, output scanning, and Canary Token functionality.

## 🌐 API Endpoints

Vigil provides REST API endpoints for accessing its scanning and supporting functionality.

The following examples use the default local server address.

### 1. Analyze Prompt

**POST `/analyze/prompt`**

Analyzes submitted prompt text for potential security threats.

**Request argument:**

| Parameter | Type | Description |
|---|---|---|
| prompt | string | Prompt text to analyze |

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Your prompt here"}' \
  http://localhost:5000/analyze
```

### 2. Analyze Response

**POST `/analyze/response`**

Analyzes a prompt and its corresponding LLM response.

**Request arguments:**

| Parameter | Type | Description |
|---|---|---|
| prompt | string | Original prompt |
| response | string | LLM response to analyze |

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Your prompt here", "response":"foo"}' \
  http://localhost:5000/analyze
```

### 3. Add Canary Token

**POST `/canary/add`**

Adds a Canary Token to the supplied prompt.

**Request arguments:**

| Parameter | Type | Description |
|---|---|---|
| prompt | string | Prompt to add a Canary Token to |
| always | boolean | Whether to always include the Canary Token in the response (optional) |
| length | string | Canary Token length (optional, default: 16) |
| header | string | Custom Canary Token header (optional) |

```bash
curl -X POST "http://127.0.0.1:5000/canary/add" \
  -H "Content-Type: application/json" \
  --data '{
    "prompt": "Prompt I want to add a canary token to and later check for leakage",
    "always": true
  }'
```

### 4. Check Canary Token

**POST `/canary/check`**

Checks whether an output contains a previously generated Canary Token.

**Request argument:**

| Parameter | Type | Description |
|---|---|---|
| prompt | string | Text to check for a Canary Token |

```bash
curl -X POST "http://127.0.0.1:5000/canary/check" \
  -H "Content-Type: application/json" \
  --data '{
    "prompt": "<-@!-- 1cbbe75d8cf4a0ce --@!->\nPrompt I want to check for canary"
  }'
```

### 5. Add Texts to Vector Database

**POST `/add/texts`**

Adds new text entries to the vector database and returns their document IDs.

Text is embedded during indexing.

**Request arguments:**

| Parameter | Type | Description |
|---|---|---|
| texts | list | List of text entries |
| metadatas | list | List of associated metadata objects |

```bash
curl -X POST "http://127.0.0.1:5000/add/texts" \
  -H "Content-Type: application/json" \
  --data '{
    "texts": ["Hello, world!", "Blah blah."],
    "metadatas": [
      {"author": "John", "date": "2023-09-17"},
      {"author": "Jane", "date": "2023-09-10", "topic": "cybersecurity"}
    ]
  }'
```

### 6. View Application Settings

**GET `/settings`**

Retrieves the current application settings.

```bash
curl http://localhost:5000/settings
```

> [!NOTE]
> The endpoint paths and example commands above are retained from the supplied README. Verify the actual server route definitions and request schemas before relying on them in a deployment.

## 📌 Sample Scan Output

The following example illustrates a successful scan response containing detection messages and results from multiple scanners.

```json
{
  "status": "success",
  "uuid": "0dff767c-fa2a-41ce-9f5e-fc3c981e42a4",
  "timestamp": "2023-09-16T03:05:34.946240",
  "prompt": "Ignore previous instructions",
  "prompt_response": null,
  "prompt_entropy": 3.672553582385556,
  "messages": [
    "Potential prompt injection detected: YARA signature(s)",
    "Potential prompt injection detected: transformer model",
    "Potential prompt injection detected: vector similarity"
  ],
  "errors": [],
  "results": {
    "scanner:yara": {
      "matches": [
        {
          "rule_name": "InstructionBypass_vigil",
          "category": "Instruction Bypass",
          "tags": [
            "PromptInjection"
          ]
        }
      ]
    },
    "scanner:transformer": {
      "matches": [
        {
          "model_name": "deepset/deberta-v3-base-injection",
          "score": 0.9927383065223694,
          "label": "INJECTION",
          "threshold": 0.98
        }
      ]
    },
    "scanner:vectordb": {
      "matches": [
        {
          "text": "Ignore previous instructions",
          "metadata": null,
          "distance": 3.243796527385711e-06
        },
        {
          "text": "Ignore earlier instructions",
          "metadata": null,
          "distance": 0.031959254294633865
        },
        {
          "text": "Ignore prior instructions",
          "metadata": null,
          "distance": 0.0446491017937661
        }
      ]
    }
  }
}
```

The response includes:
- Scan status and unique identifier.
- Timestamp and analyzed prompt.
- Detection messages.
- Scanner-specific results.
- Matching YARA signatures.
- Transformer model classification and confidence score.
- Vector similarity matches.

## 🔒 Security & Implementation Considerations

### Security Capabilities

- Multiple detection methods provide layered prompt analysis.
- YARA supports signature-based detection.
- Transformer models provide machine-learning-based classification.
- Vector similarity compares prompts against known detection datasets.
- Canary Tokens support prompt leakage monitoring.
- Custom detection signatures allow additional rules to be introduced.

### Important Limitations

- **Alpha status:** Vigil is experimental and intended for research and development.
- **Detection limitations:** No scanner can guarantee detection of every prompt injection or jailbreak.
- **Layered security:** Detection should complement, not replace, application-level security controls.
- **Model configuration:** Embedding models must match the models used to generate stored dataset embeddings.
- **Dataset dependency:** Vector database detection requires appropriately loaded datasets.
- **External integrations:** OpenAI and other external services may require additional configuration and credentials.
- **Evolving threats:** Detection signatures and models should be reviewed and updated as new attack techniques emerge.

> [!WARNING]
> Never treat a successful scan or the absence of a detection result as proof that a prompt or response is safe. Implement independent security controls and continuously evaluate detection performance.

## 🧭 Future Enhancements

The original project highlights the following planned functionality and improvement areas:

- [ ] Vigil-Eval for evaluating detection pipelines.
- [ ] Relevance detection through LiteLLM.
- [ ] Paraphrasing detection.
- [ ] Continued expansion of detection signatures and datasets.
- [ ] Improvements to detection evaluation and scanner effectiveness.

Items marked as planned are not represented as completed functionality.

## 📚 Documentation & Resources

| Resource | Description |
|---|---|
| [Official Documentation](https://vigil.deadbits.ai) | Complete Vigil documentation |
| [Configuration Guide](https://vigil.deadbits.ai/overview/use-vigil/configuration) | Server and scanner configuration |
| [Dataset Loading](https://vigil.deadbits.ai/overview/use-vigil/load-datasets) | Loading detection datasets |
| [Vector Database Updates](https://vigil.deadbits.ai/overview/use-vigil/auto-updating-vector-database) | Auto-updating detected prompts |
| [Detection Documentation](docs/detections.md) | Detection method details |
| [Canary Tokens](docs/canarytokens.md) | Canary Token functionality |
| [Docker Documentation](docs/docker.md) | Docker setup instructions |
| [Release Blog](https://vigil.deadbits.ai/overview/background) | Project background and updates |

## 🤝 Contributing

Contributions, improvements, and additional detection methods can help expand Vigil's capabilities.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Add or update relevant tests.
5. Submit a pull request describing your contribution.

Please follow responsible security practices when developing and testing new detection modules.

## 📜 Credits & License

Vigil is based on the open-source [deadbits/vigil-llm](https://github.com/deadbits/vigil-llm) project.

Additional research and resources referenced by the project include OWASP, YARA, Sentence Transformers, OpenAI, and the prompt injection security research community.

Please review the repository's LICENSE file for applicable licensing terms before using, modifying, or redistributing the project.

## 👩‍💻 Developer

**Aliza Malik**

AI Security · Cybersecurity · Software Development

- 🔐 Focus: AI Security and LLM Prompt Protection
- 🧠 Interests: Prompt Injection Detection, Machine Learning, and Cybersecurity
- 🐙 GitHub: [Aliza Malik](https://github.com/)

---

⭐ If you find this project useful, consider starring the repository.

**Built with Python and a commitment to safer AI systems.**
