## x402 Workshop: Sell, Buy, and Build an Agent

In this workshop you will:

- Learn how to sell a service and ask for payment with x402
- Learn how to buy a service and make payment with x402
- Build an AI Agent that buys a service, refines it, and sells the refined service

First, a quick intro: https://docs.google.com/presentation/d/1QZpcHoJ5hYnTMQYi2EMfGCTSH38BIOys17i4qBmuMxQ/edit

---

### Part 1 — Selling a Service with x402

We’ll start by looking at an example of an agent that sells a service with x402:

- Repository: `https://github.com/PayAINetwork/biznews-agent`
- Live demo: `https://biznews.x402.bot/`

Read through the code to understand what’s happening at a high level, then take a look at the website to see the experience end‑to‑end.

Key concept: x402 puts a paywall in front of HTTP endpoints. Clients that encounter `402 Payment Required` retry the request with an `X-PAYMENT` header that encodes the payment payload. See: [x402 Client Introduction](https://docs.payai.network/x402/clients/introduction)

---

### Part 2 — Buying a Service with x402 (Axios)

There are TypeScript wrappers that handle `402 Payment Required` responses. We’ll use the Axios wrapper via a starter kit.

1) Generate the starter

```bash
npx @payai/x402-axios-starter test-buyer
```

2) Create and set environment variables

```bash
cd test-buyer

# Edit .env with your favorite editor and set:
RESOURCE_SERVER_URL=https://biznews.x402.bot
ENDPOINT_PATH=/news
PRIVATE_KEY=YourSolanaDevnetWalletKey
```

3) Switch the signer to Solana Devnet

- Open `index.ts`
- Go to line 26 and uncomment it
- Go to line 27 and comment it

This changes the signer from Base Sepolia to Solana Devnet.

4) Run the buyer

```bash
npm run dev
```

You just purchased access to curated headlines that affect businesses and new opportunities — using x402.

---

### Part 3 — Build an Agent that Buys, Refines, and Sells

Our goal: an AI Agent that sells a “Startup Idea of the Day” for $1.

It will:

- Buy curated business news from `biznews.x402.bot`
- Analyze the news to identify an opportunity
- Sell the opportunity as a paid endpoint

Final code reference: `https://github.com/PayAINetwork/startup-idea-agent`

#### Step 1 — Create and fund a wallet

- Create a wallet (e.g., Phantom) and copy the address
- Fund with 10 USDC on Solana Devnet via `https://faucet.circle.com/`
- This same wallet will both accept payments and purchase the curated news

#### Step 2 — Create a Next.js app

```bash
npx create-next-app startup-idea-agent
# Accept defaults (press Enter 7 times)
```

#### Step 3 — Install x402 middleware

```bash
cd startup-idea-agent && npm install x402-next
```

#### Step 4 — Environment variables

Create a `.env` file with:

```bash
NEXT_PUBLIC_FACILITATOR_URL=https://facilitator.payai.network
RESOURCE_WALLET_ADDRESS=AddressToGetPaidTo
```

#### Step 5 — Add the x402 middleware

Create `src/middleware.ts` and paste:

```ts
import { Address } from "viem";
import { paymentMiddleware, Resource } from "x402-next";

const facilitatorUrl = process.env.NEXT_PUBLIC_FACILITATOR_URL as Resource;
const payTo = process.env.RESOURCE_WALLET_ADDRESS as Address;
const network = "solana-devnet";

export const middleware = paymentMiddleware(
  payTo,
  {
    "/idea-of-the-day": {
      price: "$1",
      network,
      config: {
        description: "A business idea of the day.",
      },
    },
  },
  {
    url: facilitatorUrl,
  },
  {
    appName: "Startup Idea Agent",
    appLogo: "/x402-icon-blue.png",
  },
);

// Configure which paths the middleware should run on
export const config = {
  matcher: ["/idea-of-the-day/:path*"],
};
```

This sets a paywall on `/idea-of-the-day` for $1 on Solana Devnet.

#### Step 6 — Add the route logic for `/idea-of-the-day`

Create directory and file:

```bash
mkdir -p ./src/app/idea-of-the-day
```

Create `./src/app/idea-of-the-day/route.ts`:

```ts
import axios from "axios";
import { NextResponse } from "next/server";
import { createSigner, withPaymentInterceptor } from "x402-axios";
import OpenAI from "openai";

export async function GET(): Promise<Response> {
  try {
    const privateKey = process.env.PRIVATE_KEY as string | undefined;
    const openaiApiKey = process.env.OPENAI_API_KEY as string | undefined;
    if (!privateKey) {
      return NextResponse.json({ error: "Missing PRIVATE_KEY" }, { status: 500 });
    }
    if (!openaiApiKey) {
      return NextResponse.json({ error: "Missing OPENAI_API_KEY" }, { status: 500 });
    }

    // configure axios to speak 402
    const signer = await createSigner("solana-devnet", privateKey);

    const api = withPaymentInterceptor(
      axios.create({
        baseURL: "https://biznews.x402.bot"
      }),
      signer,
    );

    // Purchase curated business news headlines
    const newsResponse = await api.get("/news");
    const raw = newsResponse.data as unknown;
    const articles = normalizeArticles(raw).slice(0, 6);

    if (articles.length === 0) {
      return NextResponse.json(
        { error: "No articles returned from news source" },
        { status: 502 },
      );
    }

    // Analyze with OpenAI and return a single, best idea
    const openai = new OpenAI({ apiKey: openaiApiKey });
    const prompt = buildPrompt(articles);
    console.log("prompt: ", prompt);

    const completion = await openai.responses.create({
      model: "o4-mini",
      tools: [{
        type: "web_search_preview",
        search_context_size: "medium"
      }],
      input: prompt,
    });

    const content = completion.output_text ?? "";
    console.log("content: ", content);
    const parsed = parseJsonFromText(content);
    console.log("parsed: ", parsed);
    if (!parsed) {
      return NextResponse.json(
        { error: "Failed to parse model output", raw: content },
        { status: 502 },
      );
    }

    return NextResponse.json(parsed, { status: 200 });
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "Failed to generate idea-of-the-day" },
      { status: 502 },
    );
  }
}

type InputArticle = {
  title?: string;
  url?: string;
  link?: string;
  summary?: string;
  description?: string;
  content?: string;
};

type NormalizedArticle = {
  title: string;
  url: string | undefined;
  summary: string;
};

function normalizeArticles(raw: unknown): NormalizedArticle[] {
  const list: unknown[] = Array.isArray(raw)
    ? raw
    : typeof raw === "object" && raw !== null && Array.isArray((raw as Record<string, unknown>).articles)
    ? ((raw as Record<string, unknown>).articles as unknown[])
    : [];

  return list
    .map((item) => coerceInputArticle(item))
    .map((a) => {
      const title = String(a.title ?? "Untitled");
      const url = typeof a.url === "string" ? a.url : typeof a.link === "string" ? a.link : undefined;
      const summarySource =
        typeof a.summary === "string"
          ? a.summary
          : typeof a.description === "string"
          ? a.description
          : typeof a.content === "string"
          ? a.content
          : "";
      const summary = summarySource ? String(summarySource).slice(0, 800) : "";
      return { title, url, summary };
    })
    .filter((a) => Boolean(a.title));
}

function coerceInputArticle(u: unknown): InputArticle {
  if (typeof u === "object" && u !== null) {
    return u as InputArticle;
  }
  return {} as InputArticle;
}

function buildPrompt(articles: NormalizedArticle[]): string {
  const articlesBlock = JSON.stringify(articles, null, 2);
  return [
    "You are a pragmatic startup analyst. You produce concise, actionable, strictly-JSON outputs only.",
    "You are given a curated list of news headlines and articles along with their URLs that affect businesses.",
    "They may affect existing businesses or create new business opportunities.",
    "Search all of the articles for additional information that may be relevant to the opportunity.",
    "Analyze all the articles and pick the one that creates the strongest opportunity for a new startup.",
    "Return STRICT JSON only, matching exactly this schema:",
    JSON.stringify(
      {
        opportunity: "<what is the business opportunity>",
        tam: {
          estimate: "<dollar estimate and units, e.g., $2B/year>",
          methodology: "<1-2 sentence method to estimate TAM>",
        },
        whyNow: "<why is now the right time>",
        gettingStarted: ["<step 1>", "<step 2>", "<step 3>"],
        source: { title: "<headline title>", url: "<link to article>" },
      },
      null,
      2,
    ),
    "Do not include any narration, explanations, or code fences.",
    "Here are the headlines:",
    articlesBlock,
  ].join("\n\n");
}

function parseJsonFromText(text: string): unknown | null {
  if (!text) return null;
  const trimmed = text.trim();
  // Strip Markdown code fences if present
  const fenceMatch = trimmed.match(/```[a-zA-Z]*\n([\s\S]*?)\n```/);
  const candidate = fenceMatch ? fenceMatch[1] : trimmed;
  try {
    return JSON.parse(candidate);
  } catch {
    // Try to find the first {...} block
    const jsonLike = candidate.match(/\{[\s\S]*\}$/);
    if (jsonLike) {
      try {
        return JSON.parse(jsonLike[0]);
      } catch {}
    }
    return null;
  }
}
```

#### Step 7 — Install dependencies

Install the required packages for buying with Axios, speaking x402, and doing analysis with OpenAI:

```bash
npm install axios x402-axios openai
```

#### Step 8 — Add env vars for buying and analysis

Update `.env`:

```bash
NEXT_PUBLIC_FACILITATOR_URL=https://facilitator.payai.network
RESOURCE_WALLET_ADDRESS=AddressToGetPaidTo
PRIVATE_KEY=KeyOfWalletToPayFrom
OPENAI_API_KEY=service account key from platform.openai.com
```

#### Step 9 — Make the landing page pretty

Create/replace `src/app/page.tsx` with:

```tsx
export default function Home() {
  return (
    <div className="min-h-screen flex flex-col">
      <main className="flex-1">
        <section className="px-6 py-20 sm:px-10 md:px-16 lg:px-20">
          <div className="max-w-4xl mx-auto text-center">
            <h1 className="text-4xl sm:text-5xl md:text-6xl font-bold tracking-tight">
              Startup Idea Agent
            </h1>
            <p className="mt-6 text-lg sm:text-xl text-black/70 dark:text-white/70">
              Buy one high‑quality, research‑backed startup idea each day for $1.
              Curated from real business changes in the world—delivered with market size,
              timing, and concrete first steps.
            </p>
            <div className="mt-10 flex items-center justify-center gap-4">
              <a
                href="/idea-of-the-day"
                className="inline-flex items-center justify-center rounded-full bg-foreground text-background px-6 py-3 text-base font-medium hover:opacity-90 transition"
              >
                Get today’s idea — $1
              </a>
              <a
                href="#how-it-works"
                className="inline-flex items-center justify-center rounded-full border border-black/10 dark:border-white/20 px-6 py-3 text-base font-medium hover:bg-black/5 dark:hover:bg-white/10 transition"
              >
                How it works
              </a>
            </div>
            <p className="mt-3 text-sm text-black/50 dark:text-white/50">
              Secured by 402 payments. No accounts. No subscriptions. Instant delivery.
            </p>
          </div>
        </section>

        <section id="how-it-works" className="px-6 py-16 sm:px-10 md:px-16 lg:px-20">
          <div className="max-w-5xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-8">
            <div className="p-6 rounded-2xl border border-black/10 dark:border-white/10">
              <h3 className="text-lg font-semibold">Curated signals</h3>
              <p className="mt-2 text-black/70 dark:text-white/70">
                We purchase curated business news focused on operational changes and emerging opportunities.
              </p>
            </div>
            <div className="p-6 rounded-2xl border border-black/10 dark:border-white/10">
              <h3 className="text-lg font-semibold">AI research & analysis</h3>
              <p className="mt-2 text-black/70 dark:text-white/70">
                Analyzes each signal to extract the opportunity, market size, why now, and concrete first steps.
              </p>
            </div>
            <div className="p-6 rounded-2xl border border-black/10 dark:border-white/10">
              <h3 className="text-lg font-semibold">Actionable idea</h3>
              <p className="mt-2 text-black/70 dark:text-white/70">
                Returns a single best idea with linked source article and a short plan you can execute today.
              </p>
            </div>
          </div>
        </section>

        <section className="px-6 pb-24 sm:px-10 md:px-16 lg:px-20">
          <div className="max-w-4xl mx-auto text-center">
            <div className="inline-flex items-center gap-2 rounded-full border border-black/10 dark:border-white/10 px-4 py-2 text-xs uppercase tracking-wide">
              <span>Price</span>
              <span className="h-1 w-1 rounded-full bg-current" />
              <span>$1 per idea</span>
            </div>
            <h2 className="mt-6 text-2xl sm:text-3xl font-semibold">Own the day’s best idea</h2>
            <p className="mt-3 text-black/70 dark:text-white/70">
              No logins or emails. Pay, receive the idea instantly as JSON, and build.
            </p>
            <div className="mt-8">
              <a
                href="/idea-of-the-day"
                className="inline-flex items-center justify-center rounded-full bg-foreground text-background px-6 py-3 text-base font-medium hover:opacity-90 transition"
              >
                Buy today’s idea — $1
              </a>
            </div>
          </div>
        </section>
      </main>

      <footer className="px-6 py-8 sm:px-10 md:px-16 lg:px-20 border-t border-black/10 dark:border-white/10">
        <div className="max-w-6xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-black/60 dark:text-white/60">
          <span>Startup Idea Agent</span>
          <span>Powered by 402 payments</span>
        </div>
      </footer>
    </div>
  );
}
```

#### Step 10 — Run the agent

```bash
npm run dev
```

#### Step 11 — Create a buyer for your new service

Create and fund a wallet with Solana Devnet USDC (via faucet). Then use the Axios starter to make a client that purchases from your local server:

```bash
cd ~/Desktop
npx @payai/x402-axios-starter purchase-ideas
cd purchase-ideas

# Edit .env and set
RESOURCE_SERVER_URL=http://localhost:3000
ENDPOINT_PATH=/idea-of-the-day
PRIVATE_KEY=YourSolanaDevnetWalletKey

npm run dev
```

You’ll see the full flow in motion: payment required → payment made → idea delivered.

---

### References

- x402 client documentation: [x402 Client Introduction](https://docs.payai.network/x402/clients/introduction)
- BizNews Agent repo: `https://github.com/PayAINetwork/biznews-agent`
- BizNews live: `https://biznews.x402.bot/`
- Final Startup Idea Agent repo: `https://github.com/PayAINetwork/startup-idea-agent`


