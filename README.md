# Auto_Suggest

A collection of browser-based developer tools served from a single Express application. The central feature is a prefix-based autosuggest engine that searches one million phrases; the other pages analyze GitHub, LeetCode and Codeforces profiles and provide a streaming chat client for Google Gemini.

## Features

| Page | Description |
|---|---|
| **AutoSuggest** | Prefix-based search suggestions over one million phrases, comparing four lookup algorithms and reporting response time. Suggestions are served by a separate backend API. |
| **GitPulse** | Analyzes any public GitHub profile, with quick links to well-known developers' profiles. |
| **LeetCode Stats** | Displays a user's LeetCode problem-solving statistics. |
| **Codeforces Insights** | Pulls live data for any Codeforces handle: rating history across contests, problems solved by difficulty, most frequent tags, verdict breakdown and languages used. |
| **AskGemini** | A streaming chat client for Google Gemini in a single HTML file, with no framework or backend. The API key is stored only in the browser. |
| **Home** | A user card demo with toggle and random-user actions. |

## Technology

- Node.js and Express (static file server)
- HTML, CSS and JavaScript, with no frontend framework
- Chart.js for the Codeforces charts
- marked and DOMPurify for rendering Gemini responses safely

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or later, with npm
- For AskGemini: a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)

## Getting started

```bash
git clone https://github.com/rmr2024/Auto_Suggest.git
cd Auto_Suggest
npm install
node server.js
```

Open `http://localhost:3002`. The port can be changed with the `PORT` environment variable.

## Project structure

```
server.js                 Express static server
frontend/
  index.html, index.js    Home page
  pages/
    autosuggest.*         Autosuggest search
    gitpulse.html         GitHub profile analysis
    leetcode-stats.html   LeetCode statistics
    codeforces-insights.html  Codeforces analytics
    askgemini.html        Gemini chat client
```
