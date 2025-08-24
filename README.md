# Jakala BackstopJS Project

This project uses BackstopJS for visual regression testing of web applications.

## Prerequisites

- Node.js (version 14 or higher)
- npm

## Installation

The project is already initialized with all necessary dependencies. If you need to reinstall:

```bash
npm install
```

## Available Scripts

- `npm test` or `npm run backstop:test` - Run visual regression tests
- `npm run backstop:reference` - Generate reference screenshots
- `npm run backstop:approve` - Approve test results
- `npm run backstop:openReport` - Open the HTML report
- `npm run backstop:init` - Initialize BackstopJS (already done)

## Getting Started

1. **Generate Reference Screenshots** (First time only):
   ```bash
   npm run backstop:reference
   ```

2. **Run Tests**:
   ```bash
   npm test
   ```

3. **View Results**:
   ```bash
   npm run backstop:openReport
   ```

## Configuration

The project is configured in `backstop.json` with:
- 3 viewports: phone (320x480), tablet (1024x768), desktop (1920x1080)
- 2 example scenarios: Google and GitHub homepages
- Puppeteer engine for screenshot capture

## Adding New Scenarios

Edit `backstop.json` and add new scenarios to the `scenarios` array:

```json
{
  "label": "Your Page Name",
  "url": "https://your-website.com/page",
  "delay": 1000,
  "misMatchThreshold": 0.1
}
```

## Workflow

1. **Development**: Make changes to your website
2. **Test**: Run `npm test` to compare against reference images
3. **Review**: Check the HTML report for visual differences
4. **Approve**: If changes are intentional, run `npm run backstop:approve`
5. **Update References**: If needed, run `npm run backstop:reference`

## Troubleshooting

- If tests fail, check the HTML report for visual differences
- Ensure your website is accessible and stable before running tests
- Adjust `delay` values if pages need more time to load
- Use `hideSelectors` to hide dynamic content that changes frequently

## Project Structure

```
jakala_backstopjs/
├── backstop.json          # Main configuration file
├── backstop_data/         # Generated test data and reports
├── package.json           # Project dependencies and scripts
└── README.md             # This file
```
