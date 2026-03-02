# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page web application for generating Chinese character learning worksheets (识字小报) for children aged 5-9. The app allows users to select a theme/scene, provide a title, and generate illustrated learning posters with vocabulary labels using AI image generation.

## Project Structure

```
hanziimg0302/
├── index.html          # Complete application (HTML + CSS + inline JS)
└── ap_doc/
    ├── api.md          # API documentation for apicore.ai
    └── tishici.md      # Prompt template reference
```

**Note:** This is a static HTML application with no build process, package manager, or backend. Simply open `index.html` in a browser to run.

## API Integration

The app uses the **apicore.ai** platform's Gemini image generation API:

- **Endpoint:** `https://api.apicore.ai/v1/chat/completions`
- **Model:** `gemini-3-pro-image-preview`
- **Format:** OpenAI-compatible chat completion API
- **Response:** Image URL embedded in Markdown format `![image](url)`

### Authentication

Requires a Bearer token from apicore.ai. The user provides this via a password input field.

## Key Components

### Vocabulary Library (`index.html:270-311`)

A JavaScript object containing pre-defined vocabulary for 8 themes. Each theme has three categories:
- `roles`: Characters/people in the scene
- `items`: Common objects/tools
- `env`: Environment and decorations

Themes: 超市, 医院, 公园, 学校, 餐厅, 交通工具, 家庭, 动物园

### Prompt Generation (`generatePrompt` function)

Constructs a detailed Chinese prompt including:
- Title and theme
- Scene composition requirements
- Mandatory vocabulary list with pinyin and characters
- Labeling rules (two-line format: pinyin + Chinese characters)
- Style specifications (children's book style, high saturation, 8k resolution)

### Image URL Extraction (`extractImageUrl` function)

Uses regex patterns to extract image URLs from API response content:
- `![image](url)` format
- `![alt](url)` format
- Direct URL patterns

## Development

### Running the App

Simply open `index.html` in a web browser. No server required.

### Adding New Themes

To add a new theme, add an entry to the `vocabularyLibrary` object in `index.html`:

```javascript
const vocabularyLibrary = {
    // ... existing themes
    '新主题': {
        roles: ['角色1 拼音 中文', '角色2 拼音 中文', ...],
        items: ['物品1 拼音 中文', '物品2 拼音 中文', ...],
        env: ['环境1 拼音 中文', '环境2 拼音 中文', ...]
    }
};
```

Then add the corresponding option to the `<select>` element with `id="theme"`.

### Modifying the Prompt Template

The `generatePrompt` function constructs the prompt using a template string. Key sections:
1. Title area (顶部大标题)
2. Main illustration (中间主画面)
3. Required vocabulary list (必画物体与识字清单)
4. Labeling rules (识字标注规则)
5. Style parameters (画风参数)

### Error Handling

The app displays error messages in a designated `#error` div. Errors can occur from:
- Missing required inputs
- API request failures
- Failed image URL extraction

## API Documentation Reference

See `ap_doc/api.md` for complete API details including:
- Request/response formats
- Model alternatives (`gemini-2.5-flash-image`, `gemini-2.5-flash-image-hd`)
- Token usage statistics
- Language examples

See `ap_doc/tishici.md` for the original prompt template specification.
