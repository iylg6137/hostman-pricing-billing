# Hostman cost explained: current prices, hourly billing, extra charges, and the smartest plan to buy

**The short answer:** Hostman cloud servers currently start at **$7 per month**, with hourly billing also available. The best value in the published range is the **4 GB RAM plan at $10/month**: it costs only $3 more than the entry plan while doubling RAM and adding 20 GB of NVMe storage.

Hostman is competitively priced for a small VPS, but the $7 headline is not the whole story. Its billing is prepaid and usage-based, stopped servers continue to incur charges, backups cost extra, and paid fees generally are not refunded. Those details matter more than shaving $3 off the monthly price.

I use affiliate links in this article and earn a commission if you sign up or buy through them. That does not change the calculations or the recommendations below. My advice is simple: choose the smallest plan that fits, test with a small prepaid balance, and do not enable automatic card top-ups unless you understand the amount Hostman will charge.

## All current Hostman cloud server plans

Hostman’s current official pricing table shows **six fixed configurations**, all with 3.3 GHz CPU cores, guaranteed RAM, NVMe storage, root access, and hourly billing. You can also create a custom configuration, but its price depends on the resources selected.

| Plan and specifications | Official price and billing | Key difference and best fit | Purchase link |
| --- | --- | --- | --- |
| **2 CPU / 2 GB RAM / 60 GB NVMe** | **$0.00956/hour** or **$7/month**; billed by the hour | Cheapest VPS; suitable for lightweight sites, small services, and experiments where RAM is not tight | [ Check the 2 GB plan on Hostman](https://hostman.com/r/bs014072) |
| **2 CPU / 4 GB RAM / 80 GB NVMe** | **$0.01366/hour** or **$10/month**; billed by the hour | Best value per GB of RAM; doubles the entry plan’s memory for $3 more | [ Buy the 4 GB value plan](https://hostman.com/r/bs014072) |
| **4 CPU / 8 GB RAM / 160 GB NVMe** | **$0.03005/hour** or **$22/month**; billed by the hour | Adds CPU and storage as well as RAM; a sensible step up for busier applications | [ See the 8 GB plan](https://hostman.com/r/bs014072) |
| **8 CPU / 16 GB RAM / 320 GB NVMe** | **$0.06557/hour** or **$48/month**; billed by the hour | More than doubles RAM and CPU compared with the $10 plan; intended for heavier workloads | [ See the 16 GB plan](https://hostman.com/r/bs014072) |
| **12 CPU / 24 GB RAM / 480 GB NVMe** | **$0.10383/hour** or **$76/month**; billed by the hour | Adds 4 cores, 8 GB RAM, and 160 GB storage over the $48 plan for $28 more per month | [ See the 24 GB plan](https://hostman.com/r/bs014072) |
| **16 CPU / 32 GB RAM / 640 GB NVMe** | **$0.13934/hour** or **$102/month**; billed by the hour | Largest fixed configuration currently listed; double the RAM of the $48 plan for just over twice the price | [ See the 32 GB plan](https://hostman.com/r/bs014072) |

Some third-party comparisons still list only four Hostman plans, stopping at 16 GB RAM. That is not the complete current selection: the official table now goes up to **16 cores, 32 GB RAM, and 640 GB NVMe for $102/month**.

The monthly figures also line up closely with 730 hours of hourly usage. For example, $0.01366 multiplied by 730 hours comes to approximately **$9.97**, matching the advertised $10 monthly price after rounding. Treat $7, $10, and the other monthly figures as the published monthly prices, not as permission to assume that partial months or deleted servers are charged as a flat monthly subscription.

You can compare the configurations or start with the entry option through my [👉 Hostman referral link for cloud servers](https://hostman.com/r/bs014072).

## The rest of Hostman’s prices

A cheap VPS does not necessarily make the cheapest complete application stack. Hostman also sells managed databases, Kubernetes, storage, load balancing, and application hosting. These are the starting prices currently displayed on its pricing overview.

| Product | Starting price and billing unit | What that price buys, and what to watch | Link |
| --- | --- | --- | --- |
| **Managed databases** | **From $6/month** | PostgreSQL, MySQL, Valkey, ClickHouse, OpenSearch, RabbitMQ, or Kafka, with provisioning and maintenance handled by Hostman. Starting price is not a quote for your chosen size. | [ Price a managed database on Hostman](https://hostman.com/r/bs014072) |
| **Managed Kubernetes** | **From $4/month** | Cluster entry pricing with managed control plane features, node groups, autoscaling, and autohealing. Do not budget a real production cluster at $4 without checking node and related resource costs. | [ Check Kubernetes pricing](https://hostman.com/r/bs014072) |
| **Load balancers** | **From $6/month** | Traffic distribution, health checks, and one endpoint across backend servers | [ Check load balancer pricing](https://hostman.com/r/bs014072) |
| **S3 object storage** | **From $1/month** | S3-compatible storage for backups, media, logs, and assets, with public or private buckets | [ Check storage pricing](https://hostman.com/r/bs014072) |
| **Backend apps** | **From $4/month** | APIs, workers, and scheduled jobs deployed from source or a Docker image; hourly payment on fixed or custom plans | [ Price a backend app](https://hostman.com/r/bs014072) |
| **Frontend apps** | **From $0.55 per 100,000 requests** | Static sites and frontends deployed from GitHub, GitLab, or Bitbucket, with custom domains and SSL | [ Check frontend app pricing](https://hostman.com/r/bs014072) |
| **AI Agents** | **From $0.48 per 1 million tokens** | Agent hosting with model choices, knowledge bases, MCP servers, and web search. The “from” rate should not be treated as a universal rate for every model and feature. | [ Check AI Agent costs](https://hostman.com/r/bs014072) |
| **Bare Metal** | **From $190/month** | A dedicated physical server without a virtualization layer, for databases, virtualization, or compute-heavy workloads | [ Check bare-metal options](https://hostman.com/r/bs014072) |

Because several entries are “from” prices, compare configurations inside the dashboard before committing to a budget. The fixed cloud-server table above is much easier to budget precisely.

## Which Hostman plan is actually worth your money?

### For most small projects: the $10 plan

The jump from 2 GB to 4 GB RAM costs **$3 per month**, or about **$0.00410 more per hour**. In exchange, you get:

- RAM doubled from 2 GB to 4 GB
- NVMe storage increased from 60 GB to 80 GB
- Better headroom for an operating system, database, caching, and application processes running together

Its cost is **$2.50 per GB of RAM**, the lowest among the six fixed plans. The $7 plan works out to $3.50 per GB.

Choose the 2 GB plan deliberately, not merely because it is first on the page. It is a reasonable starting point for a very small site, a learning server, or a lightweight service that you can resize later. Hostman says CPU, RAM, and storage can be resized from the dashboard, so you do not necessarily have to buy your expected peak capacity on day one.

### When 4 GB is too small

Move to **$22/month for 8 GB RAM** when your workload genuinely needs memory or more CPU, rather than paying for unused capacity “just in case.” This upgrade adds two CPU cores, 4 GB RAM, and 80 GB NVMe over the $10 plan.

The next large value step is less clear-cut. The **$48 plan** gives you 8 cores, 16 GB RAM, and 320 GB storage, but it costs $26 more than the $22 plan. Buy it when your workload justifies those resources, not because its cost per gigabyte looks tidy.

For databases and other compute-heavy workloads that would occupy a large virtual machine full time, it is also worth comparing the cost of a managed database or bare metal. Bare metal starts at $190/month, so it only makes financial sense when you can use a substantial amount of dedicated hardware.

## What a realistic monthly stack costs

A $7 server does not include every service your application might eventually need. These combinations use Hostman’s published starting prices, without assuming that the cheapest database or storage allocation suits production:

- **Small app on one VPS:** $10 for a 4 GB cloud server = **$10/month before extras**.
- **App plus managed database:** $10 server + $6 starting database price = **$16/month before extras**.
- **Two backend servers behind one load balancer, with a database:** two $10 servers ($20) + $6 load balancer + $6 starting database price = **$32/month before backups and other extras**.
- **Frontend hosted separately at the request starting rate:** one million requests would equal ten units of 100,000 requests, or **$2.75** at $0.55 per unit. That is simple arithmetic using the listed starting unit rate, not a complete quote for every account or traffic pattern.

For comparison, Hostman’s **Backend Apps** start at $4/month and remove the need to administer a server for supported API, worker, and scheduled-job workloads. If you do not need root access or a particular server configuration, that can be cheaper and simpler than starting with a $7 VPS. A VPS remains the more flexible choice when you want full control over the environment.

## The billing rules that can cost you money

### Hostman is prepaid, with hourly metering

Hostman uses a prepaid balance that you top up by card or PayPal, with card payments handled through Stripe. Usage is metered by the hour and deducted from the balance daily.

The billing documentation does **not** publish a minimum top-up amount or clearly state a single base currency. The pricing page can display prices in the visitor’s local currency, so check the currency shown in your own dashboard before comparing an invoice with a dollar-denominated table.

VAT treatment is another thing to verify on the first invoice rather than assume. The listed prices are the official figures, but they do not by themselves settle how tax will appear for your billing location.

### Stopping a server does not stop the bill

**A stopped server still counts as active for billing.** Only deleting it ends its charges.

That distinction is important for short experiments. If you spin up a server for a weekend, shutting it down on Sunday night is not the same as removing the billable resource. Before deleting anything, preserve whatever data you need; deletion also matters for the seven-day balance rule below.

### An empty balance can lead to permanent deletion

When billing fails or the balance is exhausted, services are suspended. You then have **seven days** to top up, after which the service resumes automatically. If you do not, all data and services can be deleted permanently.

For anything important:

1. Keep enough balance to cover more than a single daily charge.
2. Check the **Active services** tab to see what is currently being billed.
3. Use **Billing history** to reconcile charges.
4. Treat backups as a separate budget item. Backups are a paid extra, and you should not rely on a future top-up to rescue data from an expired balance.

Bare metal has an additional creation requirement: your balance must cover a full month of that server’s price before Hostman will build it. At the $190 starting price, that means having at least $190 available for such a configuration, not merely enough for a few hours.

### Automatic top-ups deserve a second look

If you save your card and leave automatic top-ups enabled, Hostman charges the card when it estimates that seven days of balance remain.

The top-up amount follows your previous payment pattern: if your last payment covered a year, it can charge a year’s worth again; otherwise it charges for one month. Failed charges are retried every six hours, with email notifications for charges and failed attempts.

This can be convenient, but it is a poor fit if you intended to make one small prepaid deposit and nothing more. During setup, the **Link your card** option is ticked by default. Untick it if you do not want the card saved, or remove it later under **Billing → Settings**. Keep the prepaid balance small while testing, and use the dashboard’s billing history to verify what is happening.

### Refunds are not part of the value proposition

Hostman’s terms state that paid subscription fees are non-refundable except where required by law. If Hostman terminates an account, amounts already paid remain non-refundable and outstanding amounts become due immediately.

There is no general money-back window to fall back on. That does not make Hostman expensive, but it changes how you should test it: use a small balance and confirm that your application runs correctly before funding months of usage.

Hostman may change subscription prices with reasonable prior notice, with changes taking effect from the end of the current billing cycle. Your renewal cost therefore should not be assumed to remain frozen indefinitely.

Payments are limited to card and PayPal; the documented options do not include cryptocurrency, bank transfer, Mir, SBP, or ruble wallets. If your card and PayPal accounts are restricted or inconvenient to fund, check that before spending time deploying.

## Free trial, uptime, backups, and support

An independent review of Hostman’s terms describes a **free trial for new accounts on request, with no card required**. Since this is granted on request rather than presented as an unconditional self-service discount, ask for it before depositing a large amount and confirm the trial credit and duration offered to your account. Do not rely on public promo codes or assume that a trial removes the non-refund rule for later paid top-ups.

Other costs and terms worth including in your decision:

- **Backups:** paid extras. Budget for them explicitly, especially with the seven-day deletion risk after a balance runs dry.
- **Uptime commitment:** a third-party terms review reports **99.98% uptime**, backed by service credits. Know how and when you must claim a credit; compensation is not automatic simply because you noticed downtime.
- **Support:** live chat, tickets, and email around the clock. The stated service targets are live-chat responses within minutes and a first ticket response within two hours.
- **Locations:** the current third-party review lists Frankfurt, Amsterdam, New York, and San Jose. Choose based on where your users and dependent services are, not solely on price.

## So, should you pay for Hostman?

Hostman makes financial sense when you want an inexpensive root-access VPS with NVMe storage, hourly metering, and the option to move into managed databases or other cloud services later. Its clearest value points are **$10 for 4 GB RAM** and, for heavier workloads, the more resource-rich configurations from $22 upward.

I would not choose it if you need a broad money-back guarantee, want to stop billing merely by shutting down a VM, or require payment methods beyond card and PayPal. Its non-refund policy and balance-depletion rules require a little discipline.

For a cautious first purchase, my sequence would be:

1. Request the free trial first, if you are a new customer.
2. Start with the **4 GB plan at $10/month**, or 2 GB at $7 only if you are confident memory will suffice.
3. Fund a small balance and verify the currency and any tax on the first charges.
4. Leave card linking and automatic top-ups off unless you want them.
5. Budget for paid backups and check **Active services** regularly.
6. Resize upward only when monitoring or real workload demand shows that you need it.

You can review the current configuration and complete checkout through [👉 Hostman’s cloud server pricing with my referral link](https://hostman.com/r/bs014072). The published prices above give you a firm baseline for comparing what you see at checkout; if a dashboard quote differs, use the configuration-specific quote and confirm its billing cycle before paying.
