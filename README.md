# One Idea, Three Posts

An n8n workflow that transforms one content idea and a selected tone into three platform-specific social media drafts using Google Gemini.

## Features

- Generate LinkedIn, X, and Instagram drafts from one idea.
- Customize the writing tone.
- Enforce a structured JSON output.
- Validate the X post character limit.
- Return the X character count and validation status.

## Technology Stack

- n8n 2.49.9
- Google Gemini 3 Flash Preview
- Basic LLM Chain
- Structured Output Parser
- JavaScript

## Workflow

1. **Manual Trigger** starts the workflow.
2. **Edit Fields** provides the idea and tone.
3. **Basic LLM Chain** sends the prompt to the AI model.
4. **Google Gemini Chat Model** generates the drafts.
5. **Structured Output Parser** enforces the output structure.
6. **Code in JavaScript** validates the X post length.

## Input Example

```json
{
  "idea": "Benefits of learning Artificial Intelligence",
  "tone": "Professional"
}
```

## Output Structure

```json
{
  "linkedin": "LinkedIn draft",
  "x": "X draft",
  "instagram": "Instagram caption with hashtags"
}
```

## X Character Validation

The workflow accepts X posts with a maximum length of 279 characters.

- 279 characters or fewer: validation passes.
- 280 characters or more: workflow throws a validation error.

## Setup and Execution

1. Start your n8n instance.
2. Import the exported workflow JSON file into n8n.
3. Configure your Google Gemini credentials in n8n.
4. Open the Edit Fields node.
5. Enter your idea and tone.
6. Execute the workflow.
7. Review the generated drafts and X validation result.

## Testing

Three different ideas and tones were tested:

| Test | Idea                                         | Tone                        | X Characters |
| ---- | -------------------------------------------- | --------------------------- | -----------: |
| 1    | Benefits of learning Artificial Intelligence | Professional                |          270 |
| 2    | Why students should learn Python programming | Friendly and Motivational   |          266 |
| 3    | How technology is changing education         | Creative and Conversational |          244 |

All three test cases passed X character validation.

A negative test with exactly 280 characters correctly triggered a validation error.

## Project Files

- `AGENTS.md` — project instructions and workflow documentation.
- Workflow JSON export — n8n workflow.
- `screenshots/` — execution and workflow screenshots.

## Security

- Configure API credentials inside n8n.
- Never hardcode API keys in workflow code.
- Never publish API keys, passwords, or other secrets.
- Review exported workflow files before sharing them publicly.
