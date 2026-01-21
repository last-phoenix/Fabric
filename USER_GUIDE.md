# Fabric User Guide

## 1. Overview
**Fabric** is an open-source framework designed to augment human capabilities using AI. Unlike many AI tools that focus on "chatting," Fabric focuses on **Patterns**—curated, highly-optimized prompts stored as Markdown files. These patterns are designed to solve specific problems (e.g., summarizing text, writing code, analyzing logs) and can be easily integrated into your command-line workflow.

## 2. Installation & Setup (Linux)

Since you are on Linux, you have two primary options: the automated installer or building from source (Go).

### Option A: One-Line Install (Recommended)
```bash
curl -fsSL https://raw.githubusercontent.com/danielmiessler/fabric/main/scripts/installer/install.sh | bash
```

### Option B: From Source (Requires Go 1.22+)
```bash
go install github.com/danielmiessler/fabric/cmd/fabric@latest
```
Ensure `$HOME/go/bin` is in your `$PATH`.

### Configuration
Once installed, run the setup wizard to configure your AI providers and paths:
```bash
fabric --setup
```
This wizard will ask for your API keys (OpenAI, Anthropic, Google, etc.) and configure your local models (Ollama).

### Using Local vs. Cloud Models
Fabric supports both.
- **Cloud**: set your API keys during setup.
- **Local (Ollama)**: Ensure Ollama is running (`ollama serve`). Fabric detects available local models.
- **Switching Models**: Use the `-m` flag.
  ```bash
  fabric --model gpt-4o --pattern summarize  # Cloud
  fabric --model llama3 --pattern summarize  # Local
  ```

## 3. Enhancing `google-cli` (gcloud) Work
Fabric can act as a powerful sidecar to your Google Cloud CLI (`gcloud`) operations.

### Generating Commands
Instead of searching through documentation, you can use Fabric to generate `gcloud` commands.

**Example using a general query:**
```bash
echo "Write a gcloud command to list all VM instances in us-central1 that are currently running, formatted as a table" | fabric --pattern provide_guidance
```

**Example using `create_command` (if you have docs):**
If you have a snippet of help text or just want strict adherence to syntax:
```bash
# Pipe your intent + optional docs
echo "Create a Pub/Sub topic named 'my-topic'" | fabric --pattern create_command
```

### Analyzing Output
You can pipe the output of `gcloud` directly into Fabric for analysis.

**Summarizing Logs:**
```bash
gcloud logging read "severity=ERROR" --limit 10 --format=json | fabric --pattern analyze_logs
```

**Explaining Configurations:**
```bash
gcloud compute instances describe my-instance --format=json | fabric --pattern explain_code
```

## 4. Enhancing Work with Jules
As an AI Agent, Jules works best with clear instructions and context. Fabric can be your "pre-processor" and "post-processor" for interactions with Jules.

### Pre-processing: Improving Your Prompts
Before you ask Jules a complex question, use Fabric to refine your prompt to be more clear and structured.
```bash
echo "I need code to deploy a k8s cluster" | fabric --pattern improve_prompt
```
*Take the output from this and paste it to Jules for a higher-quality response.*

### Post-processing: Digesting Jules's Output
If Jules generates a long explanation or a large code block, use Fabric to summarize or audit it.
- **Summarize**: `echo "Jules's long response..." | fabric --pattern summarize`
- **Review Code**: `echo "Jules's code..." | fabric --pattern review_code`

### Parallel-processing: Generating Ideas
Use Fabric to brainstorm ideas that you then feed to Jules for execution.
```bash
echo "Ways to optimize Go garbage collection" | fabric --pattern extract_ideas
```

## 5. Technical Deep Dive
For the technically curious, here is how Fabric works under the hood:

### Architecture
- **Language**: Written in Go (Golang), offering high performance and easy binary distribution.
- **Core Components**:
  - `cmd/fabric`: The main CLI entry point using `cobra`.
  - `internal`: Contains the logic for pattern loading, context management, and provider interfaces.
  - **Bridge**: It acts as a universal client (Bridge) that normalizes interactions across different APIs (OpenAI, Azure, Anthropic, Ollama).

### Patterns
Patterns are the heart of Fabric. They are simply directories in `~/.config/fabric/patterns/`.
- Each pattern folder contains a `system.md` file.
- This `system.md` is the "System Prompt" sent to the LLM.
- You can create your own patterns by simply making a new folder and adding a `system.md` file.

### Context & Sessions
- **Context**: Fabric can store user context (like your bio or project details) to personalize responses (`--context` flag).
- **Sessions**: You can maintain a conversation history (`--session` flag), allowing for multi-turn interactions even via CLI.
