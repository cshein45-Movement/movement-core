# Vercel Speed Insights Configuration

This project has been configured with Vercel Speed Insights to track Core Web Vitals and performance metrics.

## What is Speed Insights?

Vercel Speed Insights automatically tracks and reports on your application's Core Web Vitals:
- **First Contentful Paint (FCP)** - Time until first content is rendered
- **Largest Contentful Paint (LCP)** - Time until largest content is rendered
- **Cumulative Layout Shift (CLS)** - Visual stability metric
- **First Input Delay (FID)** - Interactivity metric
- **Time to First Byte (TTFB)** - Server response time

## How It's Integrated

Speed Insights is integrated following the official Next.js App Router pattern:

```tsx
// app/layout.tsx
import { SpeedInsights } from '@vercel/speed-insights/next';

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        {children}
        <SpeedInsights />
      </body>
    </html>
  );
}
```

## Usage

### Local Development
```bash
npm run dev
```

The Speed Insights component is included but won't send data in development mode.

### Production Build
```bash
npm run build
npm start
```

### Deployment to Vercel

1. **Connect your repository** to Vercel
2. **Enable Speed Insights** in your Vercel Dashboard:
   - Go to your project settings
   - Navigate to the "Analytics" tab
   - Enable "Speed Insights"
3. **Deploy** your application
4. **View metrics** in the Vercel Dashboard after users visit your site

### Deployment Routes

When deployed to Vercel, the following routes are automatically created:
- `/_vercel/speed-insights/*` - Data collection endpoints

## Viewing Metrics

After deployment and once users start visiting your site:

1. Go to your Vercel Dashboard
2. Select your project
3. Click on "Speed Insights" in the sidebar
4. View real-time performance metrics and Core Web Vitals

## Documentation

For more information, visit the official documentation:
- [Speed Insights Quickstart](https://vercel.com/docs/speed-insights/quickstart)
- [Next.js Integration](https://vercel.com/docs/speed-insights/quickstart#next.js)
- [Core Web Vitals](https://web.dev/vitals/)

## Package Version

This project uses:
- `@vercel/speed-insights` v2.1.1
- Installed on: December 24, 2026

## Notes

- Speed Insights works best on Vercel's platform
- The integration is automatic and requires no additional configuration
- Data collection only happens in production environments
- No personally identifiable information (PII) is collected
