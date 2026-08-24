# Vercel Web Analytics Configuration

## Current Status

The `@vercel/analytics` package (v2.0.1) has been installed in this project. However, **this project is a backend-only Eve AI agent application** and does not have a user-facing web frontend.

## Important Information

### Why Analytics Cannot Be Fully Configured

**Vercel Web Analytics** is designed specifically for **frontend web applications** that:
- Serve web pages to end users
- Track page views, bounce rates, and visitor interactions
- Run in web browsers (client-side tracking)

This Eve project is:
- A **backend AI agent** that runs on Vercel Functions
- Uses the **Eve framework** for AI agent workflows
- Has **no user-facing web UI** (only Slack integration via channels)
- Operates as a server-side application only

### What's Already Available

According to the Eve framework documentation, **Vercel Observability is automatically integrated** with Eve projects with no additional setup required. The Vercel dashboard will display:

- **Agent runs** and session details
- **Token usage** metrics
- **Performance** timing data
- **Tool invocations** and reasoning steps

This provides backend observability specifically designed for AI agents, which is more appropriate for this project than Web Analytics.

## How to Use Web Analytics (If Frontend is Added)

If you later add a web frontend to this project (e.g., a Next.js app with the Eve integration), here's how to configure Web Analytics:

### 1. Enable Web Analytics in Vercel Dashboard

Navigate to your project's Analytics section in the Vercel dashboard and click the "Enable" button.

### 2. Choose Integration Method Based on Your Framework

#### For Next.js App Router:
Add to `app/layout.tsx`:
```typescript
import { Analytics } from '@vercel/analytics/next';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

#### For Next.js Pages Router:
Add to `pages/_app.tsx`:
```typescript
import { Analytics } from '@vercel/analytics/next';

function MyApp({ Component, pageProps }: AppProps) {
  return (
    <>
      <Component {...pageProps} />
      <Analytics />
    </>
  );
}

export default MyApp;
```

#### For React/Create React App:
Add to your root component:
```typescript
import { Analytics } from '@vercel/analytics/react';

export default function App() {
  return (
    <div>
      <Analytics />
      {/* Your app content */}
    </div>
  );
}
```

### 3. Deploy and Verify

After deploying, check your browser's Network tab for a Fetch/XHR request to `/_vercel/insights/view` when visiting pages.

## Current Package Installation

The package has been added to your dependencies:

```json
"dependencies": {
  "@vercel/analytics": "^2.0.1"
}
```

This ensures it's ready to use when/if you add a frontend component to your project.

## Alternative: Using Eve with Next.js

If you want to add a web frontend to your Eve agent, you can integrate Eve with Next.js using the `eve/next` wrapper. See the Eve documentation for examples:
- https://vercel.com/docs/eve
- https://github.com/vercel/eve/tree/main/apps/frameworks/next

This would allow you to:
1. Serve a web UI for your agent
2. Use Vercel Web Analytics to track that UI
3. Keep your Eve agent backend functionality

## References

- [Vercel Web Analytics Quickstart](https://vercel.com/docs/analytics/quickstart)
- [Vercel Analytics Package Documentation](https://vercel.com/docs/analytics/package)
- [Eve Framework Documentation](https://vercel.com/docs/eve)
- [Eve + Next.js Integration](https://github.com/vercel/eve/tree/main/apps/frameworks/next)
