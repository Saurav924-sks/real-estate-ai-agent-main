<p align="center">
  <a href="https://brightdata.com/">
    <img src="https://mintlify.s3.us-west-1.amazonaws.com/brightdata/logo/light.svg" width="300" alt="Bright Data Logo"/>
  </a>
</p>

<h1 align="center">Real Estate AI Agent System</h1>

<p align="center">
  <strong>AI-Powered Solution for Real Estate Public Data Extraction</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.9+"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License"/>
  <img src="https://img.shields.io/badge/Powered%20by-Bright%20Data-orange?style=flat-square" alt="Bright Data"/>
  <img src="https://img.shields.io/badge/LLM-Nebius%20Qwen-purple?style=flat-square" alt="Nebius Qwen"/>
</p>

---

## 📌 Overview

**Real Estate AI Agent System** is a Python-based automation solution that combines AI agents with [Bright Data's Model Context Protocol (MCP)](https://brightdata.com/) server to extract, process, and deliver structured real estate property data from multiple public listing platforms.

Whether you're building a property analytics tool, market research pipeline, or real estate dashboard — this system handles the heavy lifting: proxy rotation, CAPTCHA solving, anti-bot bypassing, and structured JSON output, all out of the box.

**Supported Platforms:**
- [Zillow](https://brightdata.com/products/web-scraper/zillow)
- [Realtor.com](https://brightdata.com/products/web-scraper/realtor)
- Redfin
- And more...

---

## 📋 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Usage](#-usage)
- [Output Schema](#-output-schema)
- [Key Capabilities](#-key-capabilities)
- [Security Best Practices](#-security-best-practices)
- [License](#-license)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🤖 **Intelligent AI Agents** | Built with CrewAI and Nebius Qwen LLM for adaptive, context-aware data extraction |
| 🌐 **Bright Data Integration** | Seamless proxy rotation and CAPTCHA solving via the MCP server |
| 📐 **Strict JSON Schema** | Always returns `snake_case`, schema-validated structured output |
| ⚡ **Plug-and-Play** | Spin up a full real estate data pipeline in minutes |
| 🖥️ **Cross-Platform** | Runs on Windows, macOS, and Linux (Python 3.9+) |

---

## 🏗️ Architecture

```
real-estate-ai-agents/
│
├── real_estate_agents.py     # Main agent orchestration script
├── .env                      # Environment variables (API keys)
├── requirements.txt          # Python dependencies
└── README.md
```

**Data Flow:**

```
User Query → CrewAI Agent → Bright Data MCP Server → Target Website
                                                             ↓
                                              Raw HTML / Listing Data
                                                             ↓
                                         Nebius Qwen LLM Extraction
                                                             ↓
                                          Structured JSON Output ✅
```

---

## 🔧 Prerequisites

Before getting started, ensure you have the following:

- **Python** 3.9 or higher
- **Node.js** + npm — required for the Bright Data MCP server
- **Bright Data Account** — [Sign up here](https://brightdata.com/) to get your API token
- **Nebius AI API Key** — Required for the Qwen LLM

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/brightdata-com/real-estate-ai-agents.git
cd real-estate-ai-agents
```

### 2. Create a Virtual Environment

**macOS / Linux:**
```bash
python3.9 -m venv venv
source venv/bin/activate
```

**Windows:**
```bash
python3.9 -m venv venv
.\venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install "crewai-tools[mcp]" crewai mcp python-dotenv pandas
```

---

## ⚙️ Configuration

Create a `.env` file in the root of your project directory and populate it with your credentials:

```env
BRIGHT_DATA_API_TOKEN="your_bright_data_api_token"
WEB_UNLOCKER_ZONE="your_web_unlocker_zone"
BROWSER_ZONE="your_browser_zone"
NEBIUS_API_KEY="your_nebius_api_key"
```

> ⚠️ **Never commit your `.env` file to version control.** Add it to `.gitignore` to keep your credentials safe.

| Variable | Description |
|---|---|
| `BRIGHT_DATA_API_TOKEN` | Your Bright Data account API token |
| `WEB_UNLOCKER_ZONE` | Zone name for Web Unlocker proxy |
| `BROWSER_ZONE` | Zone name for Browser API |
| `NEBIUS_API_KEY` | Your Nebius AI API key for the Qwen LLM |

---

## 💡 Usage

Run the agent with:

```bash
python real_estate_agents.py
```

The script will automatically:
1. Launch the Bright Data MCP server
2. Send the target listing URL to the AI agent
3. Extract and parse property data
4. Output a structured JSON result to the console

---

## 📦 Output Schema

On a successful run, the agent returns a fully structured JSON object:

```json
{
  "address": "123 Main Street, City, State 12345",
  "price": "$450,000",
  "bedrooms": 3,
  "bathrooms": 2,
  "square_feet": 1850,
  "lot_size": "0.25 acres",
  "year_built": 1995,
  "property_type": "Single Family Home",
  "listing_agent": "John Doe, ABC Realty",
  "days_on_market": 45,
  "mls_number": "MLS123456",
  "description": "Beautiful home with updated kitchen...",
  "image_urls": [
    "https://example.com/image1.jpg",
    "https://example.com/image2.jpg"
  ],
  "neighborhood": "Downtown Historic District"
}
```

All keys follow `snake_case` convention and are schema-validated before output.

---

## 📈 Key Capabilities

- ✅ Extracts **14+ property data fields** including address, price, bedrooms, bathrooms, square footage, lot size, year built, property type, listing agent, days on market, MLS number, description, image URLs, and neighborhood
- ✅ **Schema-validated JSON output** with strict `snake_case` key formatting
- ✅ Handles **proxy rotation** and **CAPTCHA solving** transparently via Bright Data MCP
- ✅ Bypasses **anti-bot protections** on major real estate platforms
- ✅ Easily **extendable** — add new fields or data sources with minimal changes

---

## 🔒 Security Best Practices

- Store all API keys and credentials exclusively in your `.env` file — never hardcode them
- Add `.env` to your `.gitignore` before pushing to any repository
- Always validate and sanitize extracted data before passing it to downstream systems
- Respect each website's `robots.txt` and terms of service when scraping
- Rotate API tokens periodically and limit token permissions to only what is needed

---

## 📄 License

This project is licensed under the **MIT License**.
MIT License

Copyright (c) 2026 Saurav Shah

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## 👨‍💻 Developer

<p align="center">
  <table align="center">
    <tr>
      <td align="center" style="padding: 20px 40px; border-radius: 12px;">
        <img src="https://github.com/Saurav924-sks.png" width="90" height="90" style="border-radius: 50%; border: 3px solid #4A90E2;" alt="Saurav Shah Avatar"/><br/><br/>
        <strong>🧑‍🎓 Saurav Shah</strong><br/>
        <sub>🎫 Roll No: <code>24CS290</code></sub><br/>
        <sub>🏛️ Department: <code>Computer Science & Engineering</code></sub>
      </td>
    </tr>
  </table>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Student-CSE-4A90E2?style=flat-square&logo=graduation-cap&logoColor=white" alt="CSE"/>
  <img src="https://img.shields.io/badge/Roll%20No-24CS290-2ECC71?style=flat-square" alt="Roll No"/>
  <img src="https://img.shields.io/badge/Developer-Saurav%20Shah-9B59B6?style=flat-square&logo=github&logoColor=white" alt="Developer"/>
</p>

---

<p align="center">
  Built with ❤️ using <a href="https://brightdata.com/">Bright Data</a> · <a href="https://www.crewai.com/">CrewAI</a> · <a href="https://nebius.com/">Nebius AI</a>
</p>

<p align="center">
  <a href="https://brightdata.com/">
    <img src="https://mintlify.s3.us-west-1.amazonaws.com/brightdata/logo/light.svg" width="180" alt="Bright Data Logo"/>
  </a>
</p>
