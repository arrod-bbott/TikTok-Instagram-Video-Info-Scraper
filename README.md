# TikTok Instagram Video Info Scraper
>This actor scrapes video information from TikTok and Instagram URLs — extracting metadata like video URL, author, upload date, views/likes, captions, and other relevant details. Useful for social media analytics, content monitoring, or building datasets of trending content across platforms.

<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>

<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>TikTok Instagram Video Info Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>

## Introduction
Social media platforms often obfuscate metadata behind JavaScript or API calls. The TikTok Instagram Video Info Scraper loads provided TikTok or Instagram video links and extracts key metadata for each video. This provides a structured output that’s easier to analyze, store, or integrate within analytics pipelines.

### What It Does
- Accepts one or multiple TikTok / Instagram video URLs as input.  
- Loads the video page using headless browsing to handle dynamic content.  
- Extracts metadata such as video source URL, author/username, upload date, caption, views or likes, comments count (when available), and video thumbnail.  
- Returns structured JSON output for each video URL processed.

---
## Features
| Feature | Description |
|---------|-------------|
| Cross-Platform Support | Works with TikTok and Instagram video URLs. |
| Dynamic Loading Handling | Uses headless browser automation to render pages before extraction. |
| Metadata Extraction | Retrieves author name, video URL, upload date, caption, views/likes, thumbnail, and comments info. |
| Batch Processing | Supports multiple URLs per run for bulk data collection. |
| Structured Output | Returns clean JSON objects for easy downstream consumption. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| videoUrl | Direct link to the video page given as input. |
| platform | “TikTok” or “Instagram” depending on the URL. |
| author | Username or author of the video. |
| uploadDate | Date/time when the video was posted. |
| caption | Video caption or description text. |
| likes | Number of likes or hearts. |
| views | Number of views (if available). |
| comments | Number of comments (if available). |
| thumbnailUrl | URL to the video’s preview or thumbnail image. |
| videoFileUrl | Direct video file URL (when extractable). |

---
## Example Output
    
    [
      {
        "videoUrl": "https://www.tiktok.com/@user/video/1234567890",
        "platform": "TikTok",
        "author": "user",
        "uploadDate": "2025-12-04T14:22:00Z",
        "caption": "Check out my new project!",
        "likes": 1200,
        "views": 45000,
        "comments": 150,
        "thumbnailUrl": "https://.../thumbnail.jpg",
        "videoFileUrl": "https://.../video.mp4"
      },
      {
        "videoUrl": "https://www.instagram.com/p/ABCDEFG/",
        "platform": "Instagram",
        "author": "another_user",
        "uploadDate": "2025-11-29T09:10:00Z",
        "caption": "Amazing day at the beach 🌊",
        "likes": 3400,
        "views": null,
        "comments": 210,
        "thumbnailUrl": "https://.../thumbnail.jpg",
        "videoFileUrl": null
      }
    ]

---
## Directory Structure Tree
    
    tiktok-instagram-video-info-scraper/
    ├── src/
    │   ├── main.js  
    │   ├── scraper/  
    │   │   ├── browser_loader.js  
    │   │   ├── tiktok_parser.js  
    │   │   └── instagram_parser.js  
    │   ├── utils/  
    │   │   ├── request_handler.js  
    │   │   ├── retry_logic.js  
    │   │   └── logger.js  
    │   └── config/  
    │       └── settings.example.json  
    ├── data/  
    │   ├── sample_input.json  
    │   └── sample_output.json  
    ├── package.json  
    └── README.md

---
## Use Cases
- **Social media analysts** gather metadata for influencer or content trend analysis across TikTok and Instagram.  
- **Marketing teams** track content performance (views, likes, posting frequency) for competitor benchmarking.  
- **Researchers** study engagement metrics, posting patterns, or platform activity over time.  
- **Content curators** build databases of trending videos with metadata for later review or publication.  
- **Automation engineers** embed scraping into data pipelines for periodic content tracking.  

---
## FAQs

**Which platforms are supported?**  
TikTok and Instagram video URLs are supported. Non-video URLs may return empty or partial data.

**Does it extract video files?**  
When possible, the scraper returns direct video file URLs; some posts may restrict direct download, so this field may be null.

**Can I supply many URLs at once?**  
Yes — batch processing supports multiple video URLs per run.  

**What output format is returned?**  
Structured JSON with metadata fields: author, caption, likes, views, upload date, thumbnail URL, etc.  

---
### Performance Benchmarks and Results

**Primary Metric:**  
Processes video metadata in ~3–6 seconds per URL depending on page complexity and network conditions.

**Reliability Metric:**  
Handles both TikTok and Instagram link formats, with fallback logic for missing or restricted data.

**Efficiency Metric:**  
Uses browser sessions efficiently to minimize overhead when processing multiple URLs.

**Quality Metric:**  
Extracted metadata is normalized and consistent, ready for downstream analysis or storage.  


---


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
         </p>
