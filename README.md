# TechCostCalc Open Rate Cards & Remote MCP Server (2026)

Open, auditable 2026 pricing datasets for **SaaS Payment / Merchant of Record (MoR) fees, LLM APIs, AI Coding IDEs, Serverless Postgres & Cloud Egress** — powering **[TechCostCalc.com](https://techcostcalc.com)** and its free, zero-auth **Remote MCP Server** (`https://techcostcalc.com/mcp`).

## Live Interactive FinOps Calculators (Zero Login, Instant SSR)

| Category | Live Calculator |
| :--- | :--- |
| **Payment & MoR** | [Stripe Fee Calculator](https://techcostcalc.com/stripe-fee-calculator) · [PayPal Fee & Reverse Calculator](https://techcostcalc.com/paypal-fee-calculator) · [Stripe vs Polar.sh](https://techcostcalc.com/stripe-vs-polar-cost-calculator) · [Paddle vs Stripe](https://techcostcalc.com/paddle-vs-stripe-pricing) · [Lemon Squeezy Shutdown Migration](https://techcostcalc.com/lemon-squeezy-alternative) |
| **LLM & Token Pricing** | [21-Model LLM API Calculator](https://techcostcalc.com/llm-api-pricing-calculator) · [OpenAI API Cost](https://techcostcalc.com/openai-api-cost-calculator) · [Claude API Pricing](https://techcostcalc.com/claude-api-pricing) · [Gemini API Pricing](https://techcostcalc.com/gemini-api-pricing) · [GPT-5 vs Claude Sonnet 4.5](https://techcostcalc.com/gpt-5-vs-claude-sonnet-4-5-cost) · [DeepSeek vs OpenAI](https://techcostcalc.com/deepseek-vs-openai-api-cost) · [Live Token Counter](https://techcostcalc.com/token-calculator) |
| **Cloud, Dev & AI Stack** | [AWS vs Hetzner vs Cloudflare Egress](https://techcostcalc.com/aws-vs-hetzner-vs-cloudflare-cost) · [Vercel vs Cloudflare Pages](https://techcostcalc.com/vercel-vs-cloudflare-pages-cost) · [Supabase vs Neon vs RDS](https://techcostcalc.com/supabase-vs-neon-vs-rds-cost) · [Cursor vs Windsurf vs Claude Code](https://techcostcalc.com/cursor-vs-windsurf-vs-claude-code-cost) · [GPU Cloud H100/B200](https://techcostcalc.com/gpu-cloud-pricing-comparison) |
| **FX & SaaS Ops** | [Wise vs Revolut Business](https://techcostcalc.com/wise-business-vs-revolut-business) · [Wise vs PayPal FX Loss](https://techcostcalc.com/wise-vs-paypal-fx-calculator) · [Make vs Zapier vs n8n](https://techcostcalc.com/make-vs-zapier-vs-n8n) · [beehiiv vs Substack](https://techcostcalc.com/beehiiv-vs-substack) |

## Connect to the Remote MCP Server (Claude, ChatGPT, Cursor)

No API key required. Add the streamable HTTP MCP endpoint directly to your AI client:

```json
{
  "mcpServers": {
    "techcostcalc": {
      "url": "https://techcostcalc.com/mcp"
    }
  }
}
```

- **MCP Discovery Card:** `https://techcostcalc.com/.well-known/mcp/server-card.json`
- **Exposed Read-Only Tools (8):**
  1. `calculate_mor_fees`
  2. `calculate_paypal_fees`
  3. `calculate_llm_api_cost`
  4. `estimate_llm_tokens`
  5. `compare_automation_tco`
  6. `compare_newsletter_platforms`
  7. `compare_business_fx`
  8. `compare_cloud_hosting_tco`

## Quick REST API Example

```bash
curl -s https://techcostcalc.com/api/simulate \
  -H "content-type: application/json" \
  -d '{"tool":"paypal","input":{"amountUsd":1000,"paymentType":"domestic_standard","mode":"reverse_gross"}}'
```

## Open Reference Dataset

See [`data/saas-llm-rates-2026.json`](./data/saas-llm-rates-2026.json) for audited 2026 fee & API rate cards.

## License

MIT — built and maintained by [TechCostCalc](https://techcostcalc.com).
