# Assignment 03 — One Idea, Three Posts

## 1. Project Overview

This project is an n8n workflow that takes one content idea and a selected tone, then generates three platform-specific social media drafts:

- LinkedIn
- X (Twitter)
- Instagram

The workflow uses an AI language model to generate the content and validates the X post character limit before returning the final result.

## 2. Technology Stack

- **Automation platform:** n8n (version 2.49.9)
- **AI model:** Google Gemini 3 Flash Preview
- **Workflow language:** JavaScript
- **AI output validation:** Structured Output Parser

## 3. Workflow Architecture

The workflow follows this sequence:

1. **Manual Trigger:** Starts the workflow manually.
2. **Edit Fields:** Provides the input fields `idea` and `tone`.
3. **Basic LLM Chain:** Sends the idea and tone to the AI model with the content-generation prompt.
4. **Google Gemini Chat Model:** Generates the social media drafts.
5. **Structured Output Parser:** Enforces the required JSON structure.
6. **Code in JavaScript:** Checks the X post character count and returns the final output.

## 4. Input Format

The workflow accepts two input fields:

- `idea`: The topic or idea for the social media posts.
- `tone`: The desired writing tone.

Example:

```json
{
  "idea": "Benefits of learning Artificial Intelligence",
  "tone": "Professional"
}
```

## 5. Output Format

The workflow returns three fields:

```json
{
  "linkedin": "A professional LinkedIn post.",
  "x": "A concise post for X.",
  "instagram": "An engaging Instagram caption with hashtags."
}
```

### Platform Requirements

- **LinkedIn:** Professional content written in a few short paragraphs.
- **X:** Engaging content with fewer than 280 characters, including spaces and punctuation.
- **Instagram:** An engaging caption with relevant hashtags.

## 6. X Character Validation

The JavaScript Code node:

- Reads the generated X post.
- Calculates its character count using `.length`.
- Throws an error if the count is 280 or greater.
- Returns the character count and validation status when the post passes.

The maximum allowed length is 279 characters.

## 7. How to Execute

1. Open the workflow in n8n.
2. Open the Edit Fields node.
3. Enter an idea and a tone.
4. Execute the workflow.
5. Review the generated LinkedIn, X, and Instagram drafts.
6. Check the X character count and validation status.

## 8. Testing

The workflow was tested with three different ideas and tones:

| Test | Idea                                         | Tone                        | X Characters |
| ---- | -------------------------------------------- | --------------------------- | -----------: |
| 1    | Benefits of learning Artificial Intelligence | Professional                |          270 |
| 2    | Why students should learn Python programming | Friendly and Motivational   |          266 |
| 3    | How technology is changing education         | Creative and Conversational |          244 |

All three test cases passed X character validation.

A negative test using exactly 280 characters correctly produced a validation error.

## 9. Credentials and Security

- Configure Google Gemini credentials inside n8n.
- Never hardcode API keys in JavaScript or prompts.
- Never commit API keys, passwords, or other secrets to GitHub.
- Check exported workflow files before sharing them publicly.
- Keep credentials private and use n8n's credential management.

## 10. Project Scope

This assignment focuses on generating structured social media drafts and validating the X character limit.

Automatic publishing, scheduling, image generation, human approval, and reviewer-based rewriting are outside the current assignment scope.
