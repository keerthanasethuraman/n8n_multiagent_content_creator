# LinkedIn Multi-Agent Content Creator

This n8n workflow collects a LinkedIn post topic, drafts and reviews the post with OpenAI agents, requests approval by email, and records approved posts in Google Sheets.

## Workflow

```text
Form submission
  -> Writer Agent
      -> Reviewer Agent
          -> Gmail approval request and wait
  -> Check approval
      -> Approved: append topic, image preference, and post to Google Sheets
      -> Not approved: stop without writing a row
```

## Form Inputs

The form asks for:

- **Topic** — the subject of the LinkedIn post.
- **Need Image** — whether an image is requested (`Yes` or `No`).

## Agents and Approval

- **Writer Agent** uses the configured OpenAI chat model to draft a LinkedIn post and calls the Reviewer Agent.
- **Reviewer Agent** edits the draft and sends it for Gmail approval. The workflow waits for the recipient's response.
- The approval result is returned as JSON. The workflow checks the `approved` value and proceeds only when it is `true`.

## Saving Approved Posts

When approved, the Google Sheets node appends a row with:

- `Topic` — the submitted topic.
- `Image` — the submitted image preference.
- `post` — the final reviewed post.

Make sure the selected spreadsheet and worksheet are correct and have columns matching the fields being recorded.

## Setup

1. Import `MultiAgent -Content Creator.json` into n8n.
2. Configure or select the OpenAI credentials for both agent model nodes.
3. Configure or select the Gmail credential used by the approval node, and verify its recipient and approval settings.
4. Configure or select the Google Sheets credential and choose the destination spreadsheet and worksheet.
5. Test the workflow with both approval and rejection responses.
6. Activate the workflow when it is ready for use.

Keep the existing `credentials` sections in the exported workflow intact. Manage credential secrets through n8n's credential manager, not in this README or directly in node parameters. Review private recipient, spreadsheet, and webhook settings before sharing the workflow export.

## Image Generation Note

The form collects an image preference and the Writer Agent prompt mentions image generation, but this workflow export does not include a separate image-generation node or connected image tool. Selecting `Yes` does not, by itself, create or save an image.

## Status

The exported workflow is currently inactive (`active: false`). It must be activated in n8n for normal form-triggered use.
