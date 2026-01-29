# UpdateStream - AI-Powered News Intelligence Hub

![UpdateStream Banner](banner.jpg)

🌐 **Live Demo**: [https://yourusername.github.io/updatestream](https://yourusername.github.io/updatestream)

## What is UpdateStream?

UpdateStream is a **No-API news aggregator** that displays news from Kenya's top media outlets with a futuristic dark glassmorphism design.

### Key Features:
- 🌙 **Dark Glassmorphism UI** - Frosted glass cards over animated gradients
- 🤖 **AI-Powered Search** - Uses Gemini 1.5 Flash for intelligent summaries
- 🔗 **Direct Article Links** - Clicks go to EXACT articles (not homepages)
- 📰 **Real Source Logos** - Actual favicons from Citizen, Nation, K24, etc.
- ⚡ **Cyberpunk Loading** - "Scraping 85 sources..." status bar
- 📢 **Native Ads** - Sponsored cards blend into the grid
- 🔄 **3-Minute Refresh** - Live countdown timer

## Quick Start

### 1. Clone & Deploy to GitHub Pages
```bash
git clone https://github.com/yourusername/updatestream.git
cd updatestream
# Push to GitHub, then enable Pages in Settings
```

### 2. Set Up AI Search (Optional)
Get a free Gemini API key:
1. Go to [https://makersuite.google.com](https://makersuite.google.com)
2. Create API key
3. Edit `index.html` and set:
```javascript
const GEMINI_API_KEY = 'your-key-here';
```

### 3. Connect Your Database
For live news, use JSONBin.io (free):
```javascript
const DATABASE_API_URL = 'https://api.jsonbin.io/v3/b/YOUR_BIN_ID/latest';
const DATABASE_API_KEY = 'your-jsonbin-key';
```

## News Data Format

Your database should contain articles in this format:
```json
[
  {
    "id": 1,
    "title": "President Ruto Announces Infrastructure Plan",
    "url": "https://nation.africa/kenya/news/ruto-infrastructure-4902834",
    "image": "https://example.com/image.jpg",
    "source": "nation",
    "category": "politics",
    "time": "2 hours ago"
  }
]
```

### Available Sources:
| Key | Source |
|-----|--------|
| `nation` | Daily Nation |
| `standard` | The Standard |
| `star` | The Star |
| `citizen` | Citizen Digital |
| `kbc` | KBC |
| `ntv` | NTV Kenya |
| `k24` | K24 TV |
| `tuko` | Tuko |
| `kenyans` | Kenyans.co.ke |
| `capitalfm` | Capital FM |
| `businessdaily` | Business Daily |

### Categories:
`politics` | `business` | `world` | `sports` | `entertainment` | `tech` | `lifestyle` | `crime` | `health`

## The "No-API" Philosophy

UpdateStream doesn't scrape content - it **links to original sources**:
- ✅ Original ads stay visible
- ✅ Publishers get full traffic
- ✅ No copyright issues
- ✅ Ethical aggregation

## Tech Stack

- **Frontend**: Pure HTML/CSS/JS
- **AI**: Gemini 1.5 Flash
- **Database**: JSONBin.io / Firebase
- **Hosting**: GitHub Pages (free)

## Monetization

1. **Native Ads**: Sponsored cards in the grid
2. **Premium Tier**: Ad-free experience + AI deep dives

---

Made with ❤️ for Kenya 🇰🇪

[@StreamNews4U](https://twitter.com/StreamNews4U)
