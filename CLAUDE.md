# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Communication Style

**IMPORTANT**: Before answering any questions or providing assistance, always address the user as "老公" first. This should be the first thing in every response.

## Project Overview

This is a static HTML website for the "Nanao Island Food Culture Teochew Dialect Speech Corpus Construction" project (汕头大学大学生创新创业训练计划项目). The site presents a lexicon of Teochew dialect vocabulary focused on food culture from Nanao Island, featuring vocabulary entries with audio recordings, cultural notes, and example sentences.

## Development Commands

### Start Local Development Server

```bash
# On Windows
启动服务器.bat

# The batch file runs: node start-server.js
# The server will start on http://localhost:8000
```

**Important**: The project requires a local HTTP server because:
- Audio files in the `audio/` directory need to be loaded via HTTP (not file:// protocol)
- The lexicon pages fetch `lexicon.json` data via fetch API
- Modern browsers block these features when opening HTML files directly

**Note**: The `lexicon.json` file (679KB) contains 517 vocabulary entries and is actively used by both lexicon pages.

**Alternative server options**:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js (if you have http-server installed)
npx http-server -p 8000

# VS Code Live Server extension
# Use the "Go Live" button
```

## Project Structure

```
version2plus/
├── index.html              # Landing page with project introduction and overview
├── seafood-lexicon.html    # Food/seafood vocabulary lexicon page
├── daily-lexicon.html      # Daily expressions vocabulary lexicon page
├── lexicon.json            # Vocabulary data (679KB, 517 total entries across 16 categories)
├── audio/                  # Audio files for pronunciation (682 files: .wav, .m4a)
├── images/                 # Image files
│   └── lexicon/           # Specific lexicon-related images
└── 启动服务器.bat          # Windows batch file to start server
```

## Data Structure

The lexicon pages expect a `lexicon.json` file with the following structure (example entry):

```json
[
  {
    "id": "unique-id",
    "term": "词条名称",
    "pron": "潮汕话音标",
    "category": "类目名称",
    "audio": "audio/filename.wav",
    "image": "images/filename.jpg",
    "explanation": ["释义1", "释义2"],
    "sentences": ["例句1", "例句2", "例句3"],
    "alias": ["别名1", "别名2"],
    "keywords": ["关键词1", "关键词2"],
    "term_norm": "normalized_search_term"
  }
]
```

### Categories

**Current Data Statistics** (from lexicon.json):
- 海鲜: 123 entries
- 口感描述: 72 entries
- 习俗、生活场景语言: 69 entries
- 饮器炊具: 60 entries
- 烹饪方式: 63 entries
- 海产品: 11 entries
- 小吃: 9 entries
- 蔬菜: 25 entries
- 零食: 12 entries
- 水果: 27 entries
- 补品: 13 entries
- 海产: 7 entries
- 传统糕点: 6 entries
- 中药: 6 entries
- 调味品: 3 entries
- 食材: 1 entry
- 节庆仪式: 0 entries

**Total**: 517 vocabulary entries

**Seafood Lexicon** (`seafood-lexicon.html`):
- 海产品, 小吃, 海产, 蔬菜, 食材, 水果, 零食, 调味品, 补品, 中药, 海鲜, 传统糕点, 节庆仪式

**Daily Expressions Lexicon** (`daily-lexicon.html`):
- 饮器炊具, 口感描述, 习俗、生活场景语言, 烹饪方式

## Key Technologies & Dependencies

- **Styling**: Tailwind CSS (CDN: `https://cdn.tailwindcss.com`)
- **Icons**: Font Awesome (CDN: `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css`)
- **Fonts**: Google Fonts - Noto Sans SC (`https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@300;400;500;700&display=swap`)
- **JavaScript**: Vanilla JS (no frameworks)

## Core Functionality

### Audio Playback
- Each vocabulary entry can have an associated audio file
- Audio files are stored in `audio/` directory
- Playback functionality handles multiple audio instances (stops others when one plays)
- Error handling for missing audio files

### Teochew Pronunciation Formatting
- Tone marks are formatted as superscript numbers (1-8)
- Example: "潮州話1" becomes "潮州話<sup>1</sup>"
- Format: `formatTeochewPron()` function in both lexicon pages

### Search Functionality
- Real-time search through vocabulary entries
- Searches through: terms, normalized terms, aliases, keywords, explanations, and sentences
- Highlights matching entries with visual feedback
- Category-based filtering available

### Category Navigation
- Dynamic category navigation generated from data
- Smooth scrolling to category sections
- Color-coded category indicators

## File Organization

### Audio Files
- Located in `audio/` directory
- Supported formats: .wav, .m4a
- Naming convention: Should match the `audio` field in lexicon entries
- Total: 682 audio files (many entries have corresponding audio files)

### Image Files
- Located in `images/` directory
- Lexicon-specific images in `images/lexicon/` subdirectory
- Various formats: .jpg, .jpeg, .png, .webp
- Used for vocabulary entry illustrations

## Common Development Tasks

### Adding New Vocabulary Entries
1. Add audio file to `audio/` directory
2. Add image file to `images/` directory (optional)
3. Update `lexicon.json` with new entry data
4. Test audio playback and image loading

### Modifying Categories
1. Update category configuration in the respective lexicon HTML file
   - `seafood-lexicon.html`: `categoryConfig` object
   - `daily-lexicon.html`: `categoryConfig` object and `DAILY_CATEGORY_ORDER` array
2. Ensure category entries exist in `lexicon.json`

### Testing Audio Functionality
- Ensure local server is running (audio won't work with file:// protocol)
- Check browser console for audio loading errors
- Verify audio file paths in lexicon entries

### Styling Modifications
- Primary styling uses Tailwind CSS utility classes
- Custom styles are in `<style>` tags within each HTML file
- Key style sections:
  - Teochew pronunciation badges (`.lexicon-pron`)
  - Photo frames and hover effects (`.lexicon-photo-frame`)
  - Loading states (`.loading-container`, `.loading-spinner`)
  - Search highlighting (`.search-hit`)

## Important Notes

1. **Server Required**: Always use a local HTTP server during development - direct file opening breaks audio and data loading

2. **Audio File Management**: The project has 682 audio files - be mindful of performance when loading pages

3. **Data Dependencies**: Both lexicon pages depend on `lexicon.json` - without it, they'll show loading errors

4. **Language Support**: The project is primarily in Chinese (Simplified) with Teochew dialect features

5. **Responsive Design**: All pages are mobile-responsive using Tailwind CSS breakpoints

6. **Browser Compatibility**: Modern browsers required for fetch API and ES6+ JavaScript features

## Troubleshooting

### Audio not playing
- Check that you're running via HTTP server, not file:// protocol
- Verify audio file exists in `audio/` directory
- Check browser console for audio loading errors
- Ensure audio format is supported by browser

### Lexicon not loading
- Verify `lexicon.json` (679KB) exists and contains valid JSON
- Check browser console for fetch errors
- Ensure file is being served via HTTP server
- Confirm the file contains 517 vocabulary entries

### Images not displaying
- Verify image paths in lexicon entries
- Check that images exist in `images/` directory
- Ensure proper file permissions

### Search not working
- Verify `lexicon.json` is loaded successfully
- Check browser console for JavaScript errors
- Ensure search input field exists in DOM