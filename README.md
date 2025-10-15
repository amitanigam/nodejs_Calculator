# Node.js Calculator

Simple Node.js practice project — Calculator

## Project Overview
Ye project ek basic Node.js HTTP server hai jisme:
- Home page (`/`) par welcome message dikhta hai.
- `/calculator` route par ek form hai jisme do numbers enter karke **Sum** button se submit karte hain.
- Server POST request receive karke dono numbers add karta hai aur result ko `/calculate-result` (ya result page) par dikhata hai.
- Project me modules/files: `app.js`, `calculator.js`, `sum.js`, `index.html`, `calculate-result` (folder/file) etc.

## Requirements
- Node.js (v14+ recommended)
- Git (for cloning / version control)

## How to download (clone) the project
Open terminal / PowerShell and run:
```bash
git clone https://github.com/amitanigam/nodejs_Calculator.git

## How to run locally
cd nodejs_Calculator
# optional - only if package.json exists
node app.js
http://localhost:3004

