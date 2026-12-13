# Cost and billing

Status: Draft for review
Last updated: 2026-12-12

Frontier models, cloud compute, storage and other outside services cost money. This note describes how the product estimates what something will cost, shows what has been spent, and keeps the account details it needs. It describes behaviour, not implementation.

## Short answer

- Everything that can cost money is metered as it happens, and each record says which part of the product caused it (the **tool**) and which outside thing charges for it (the **service**).
- Spend is the metered usage multiplied by a price. Prices are **fetched from the providers' own APIs** (Google Cloud, AWS, a node provider) wherever the provider publishes them, and entered by hand otherwise. The result is an **estimate**, shown as one.
- **Billed amounts are brought in** from cloud providers and hosted model providers and shown beside the estimate, so the difference is visible.
- **Shared hardware** such as the rack is a **fixed cost** the team adds itself, and the team decides how, or whether, it is spread across the work.
- An estimate is shown **before** anything that costs is started, spend so far is shown **while** it runs, and a forecast is shown for the billing period.
- A **billing dashboard** shows spend over time as a stacked bar chart, by tool or by service, at a chosen aggregate (hour, day, week, month or year), with a table beneath it broken down by tool and service at the same aggregate.
- **Billing settings** hold the billing period, currency, price list, billing accounts and budgets.
- Every credential the product needs to build, train, store and monitor models is a secret of a known kind. Secrets are kept in a secret store: the operating system's keychain on a single machine, and an encrypted server store or a secret manager on a shared server. LastPass is not recommended as that store; see below.

The product does not take payments, hold card numbers, or issue invoices. It reports what the team's own accounts are being charged.

## What costs money

| Service | What is measured | Where the price comes from |
|---|---|---|
| Cloud compute (Google Cloud, AWS) | Time a machine is held, by machine type and accelerator, including while a run is paused | Fetched from the provider's price API, per hour per machine type and region |
| Node provider | Time a node is held, by node type | Fetched from the provider's API |
| Container cluster and virtual machines | Time and resources a job holds | Fetched where they run on a provider that publishes prices; otherwise a fixed cost the team adds |
| Local machine and the team's rack | Time and resources a job holds | Nothing per hour. The team adds what the hardware costs as a fixed cost, and chooses how to spread it. |
| Artifact storage | Amount held over time: snapshots, exports, datasets, prediction records | Fetched from the provider's price API, per gigabyte per month |
| Data transfer | Amount moved out of a provider, where the provider reports it | Fetched from the provider's price API, per gigabyte |
| Hosted model providers (Claude, OpenAI) | Tokens in and out, per model, per reply | Fetched where the provider offers prices through its API; otherwise entered by hand and checked against the billed amounts brought in |
| Self-hosted models (Qwen, Gemma 4) | Tokens in and out | Nothing per token. Their hardware is a fixed cost. |
| Embeddings for the documentation index | Tokens | As for the model that produces them |

## Tools and services

Every usage record carries both.

| Tools: the part of the product that caused the spend | Services: who charges for it |
|---|---|
| Training runs | Google Cloud |
| Studies and tuning | AWS |
| Pipelines | Node provider |
| Predictions: playground, batch jobs, endpoints | Object storage |
| Online learning layers | Claude |
| Assistant, by agent | OpenAI |
| Storage: snapshots, datasets, prediction records | Local and rack |
| Fixed costs that are not spread | Services the team names for its fixed costs |
| Other: evaluation, drift checks, the documentation index | Other |

A record also names the project, the user, the compute target or connection, and the thing itself: the run, study, pipeline run or conversation. That is what lets a bar on the chart be opened to see what is inside it.

A run started by a pipeline is counted under Pipelines, and a trial started by a study under Studies and tuning, so that each total answers "what does this activity cost us". The run itself is still named on the record.

## Where prices come from

Prices are fetched, not typed, wherever a provider publishes them.

| Source | Used for | How current |
|---|---|---|
| The provider's price API | Google Cloud and AWS compute, storage and data transfer; a node provider's node types | Fetched on a schedule, daily by default, and on request |
| Entered by hand | Anything with no price API, and hosted model prices where the provider does not offer them through its API | Carries the date it was last confirmed |
| A fixed cost | Hardware the team owns or rents at a flat rate | As the team entered it |

How fetched prices behave:

- **Each price records where it came from**: "fetched from Google Cloud, today" or "entered by hand, 3 December".
- **Only what is in use is fetched.** The product asks for the machine types, regions and storage classes its compute targets and artifact store use, not a provider's whole catalogue.
- **A change takes effect from the day it is fetched.** The old price stays on the spend already recorded.
- **A fetched price is the list price.** A team with a negotiated rate or a committed-use discount can set an adjustment on a service (a percentage, or its own price for an item), which is applied on top and shown as an adjustment.
- **When a fetch fails, the last price is kept** and its age is shown. After 7 days without a successful fetch the price is flagged.
- **Reading prices needs little or no permission**, since list prices are public for the large providers. Where a credential is needed, it is a secret of the kind "price and billing access" (below).

"A node provider that scales" is read here as a provider that rents GPU nodes on demand through an API and can add nodes as jobs need them. It is treated like a cloud provider: a compute provider, a price source and a billed-amount source. See assumption A26.

## Billed amounts

The estimate answers "what is this costing right now". The provider's own figure answers "what were we charged". Both are shown.

| Brought in from | What | How |
|---|---|---|
| Cloud providers: Google Cloud, AWS, the node provider | What was billed, by day, service and item, with the labels on each resource | The provider's billing export or cost report, read with a credential that can read billing and nothing else |
| Hosted model providers: Claude, OpenAI | Usage and cost by day and model | The provider's usage and cost report |

- **Matching.** Everything the product starts is labelled with its project and run. Billed lines that carry those labels are matched to the product's own records. Lines that do not are shown separately as "not started by EpochMirror", so the difference between the two totals is explained, not hidden.
- **Billed amounts arrive late**, often a day or more behind. The dashboard says "billed through" a date. For the days after it, only the estimate exists.
- **The dashboard can show** estimated, billed, or both. With both, the table has a column for each and a column for the difference.
- **A large difference is a health rule** (E-6): it usually means a discount the adjustment does not reflect, a wrong hand-entered price, or resources running outside the product.
- **Hosted model prices can be checked this way.** Where a model's price was entered by hand, the billed amount divided by the usage shows whether it is still right.

## Fixed costs and shared hardware

The rack, a rented cluster at a flat rate, a licence: these cost the same whether or not anything runs. The product does not try to work out what they cost. The team adds them, and decides how they are counted.

A fixed cost has a name, an amount, a period (per month, per year, or once), a start date, an optional end date, and the service it belongs to (an existing one, or a name the team gives, such as "Rack lease").

The team then chooses how it is spread. The calculation is theirs.

| Choice | What the dashboard shows |
|---|---|
| Not spread (the default) | Its own line, "Fixed costs", outside the tools. A switch on the dashboard includes or leaves out fixed costs. |
| By use | Divided among the jobs that used that hardware in the period, in proportion to the resource-hours each held. Idle time is either shared out as well, or left as its own line "unused capacity"; the team picks. |
| By shares the team sets | Divided among projects by percentages the team enters |
| As a rate the team works out | The team enters its own rate per resource-hour for the hardware. The product offers the arithmetic ("$2,400 a month over 8 GPUs is $0.41 per GPU hour at full use") but the team sets the figure. |

On the chart, a fixed cost is spread evenly over time within its period, so a monthly amount appears as an equal part in each day or hour. Usage on shared hardware is always metered, whatever is chosen, and usage records can be exported for a team that wants to do its own allocation elsewhere.

## Estimates, not invoices

The estimate is usage measured by the product, multiplied by list prices and any adjustment the team set. It differs from the provider's bill in ways the product cannot see until the billed amounts arrive:

- credits, committed-use discounts and negotiated rates;
- free allowances;
- taxes;
- charges the product did not cause: a machine someone started by hand, other teams on the same account;
- a provider that rounds time differently from the product.

So:

- Every figure is labelled "estimated" and the dashboard lists what is not included.
- Spend is recorded with the price in force at the time. Changing a price later does not rewrite history.
- A service in use with no price shows as "unpriced", with its usage, not as zero.
- Billed amounts are brought in from cloud providers and hosted model providers and shown beside the estimate, with the difference (above).

## Three kinds of estimate

| When | What is shown | Worked out from |
|---|---|---|
| Before starting | A range: "about $0.40 to $0.70, 20 to 35 minutes" | The price for the chosen target and resources, and how long similar jobs took: the same model and data size, or the planned iterations and a short timing run. Where there is too little to go on, it says so and gives the price per hour alone. |
| While it runs | Spend so far and a projected total | Time held so far, progress through the planned work, and the price |
| For the period | A forecast to the end of the billing period, per project and in total | Spend so far and the recent daily pace, with scheduled pipelines added. Shown with a range, and compared with the budget. |

The same holds for the assistant. A proposed action that spends shows its estimate on the card (AST-18). A reply from a hosted model shows what it cost. Before a large request goes to a hosted model, the panel says roughly what it will cost.

Before-the-fact estimates for training are rough. A run that fails early costs less than estimated, and one the user keeps paused on a paid machine costs more. The estimate states its range and what it assumed.

## The billing dashboard

One screen, reached from the navigation rail.

| Part | Content | Form |
|---|---|---|
| Filters | Time range; aggregate (hour, day, week, month, year); group by (tool or service); showing (estimated, billed, or both); fixed costs included or not; project; user; compute target or connection; billing account | One row above everything |
| Headline tiles | Estimated spend in the range; change against the previous range of equal length; forecast for the current billing period; budget remaining | Stat tiles |
| Spend over time | One bar per period at the chosen aggregate, stacked by tool or by service | Stacked bar chart |
| Breakdown table | The same range, aggregate and filters, by tool and service | Table |
| Budgets | Each budget in scope: used, forecast, limit | A list, one row per budget |
| Largest items | The runs, studies, pipeline runs and conversations that cost most in the range | Ranked list |

### The chart

A stacked bar chart in the manner of a cloud provider's billing report.

- **One bar per period.** The aggregate control sets the period: hour, day, week, month or year. Changing it redraws the same range at the new grain, so a spike seen by day can be opened by hour, and a month can be compared with the months before it.
- **Stacked by tool or by service.** A control switches between the two. The same data, cut two ways.
- **One vertical scale**, in the installation's currency, starting at zero.
- **At most eight segments.** The seven largest and "Other". The table has the rest.
- **Colour follows the tool or the service, not its rank.** "Assistant" keeps its colour when a filter removes "Training runs", and from one visit to the next.
- **A thin gap between segments and between bars**, so that neighbours are told apart without relying on colour alone.
- **A legend**, in the same order as the stack. Selecting an entry shows that segment alone; the table follows.
- **The period still in progress is drawn differently** (lighter, with a dashed top) and labelled "so far", so that today is not read as a drop.
- **The budget**, where one applies to the view, is a dashed reference line when the aggregate matches the budget's period.
- **The previous range**, when "compare" is on, is a short marker across each bar at the total for the matching earlier period. It is not a second set of bars and not a second scale.
- **Hovering a bar** lists every segment with its amount and the bar's total. Selecting a segment opens what is inside it.
- **A table view** of the chart's own numbers, as every chart has.

Sensible ranges go with each aggregate, so that a chart is never thousands of bars:

| Aggregate | Longest range offered | Compared with |
|---|---|---|
| Hour | 7 days | The same hours a week earlier |
| Day | 90 days | The days before |
| Week | 1 year | The weeks before |
| Month | 3 years | The months before, or the same months a year earlier |
| Year | Everything kept | The years before |

Colours for the eight tools and eight services are a categorical palette. Like the rest of the product's chart colours, they have not been chosen or checked for colour-blind readers; that is done when the design system is built (DSH-9). They must not reuse the colours reserved for status.

### The table

Beneath the chart, always at the chosen range, aggregate and filters.

| Column | Content |
|---|---|
| Tool | The part of the product |
| Service | Who charges |
| Usage | The amount, with its unit: GPU hours, gigabyte-months, million tokens |
| Estimated spend | For the range |
| Share | Of the range's total |
| Change | Against the previous range of equal length, as an amount and a percentage |
| Per period | Optionally, one column per period at the chosen aggregate, so the table holds the same numbers as the chart |

One row per pair of tool and service that has usage. Rows can be grouped by tool with services beneath, or by service with tools beneath. Any column sorts. A total row sits at the foot. The table can be exported.

A row opens to the things that caused it, ranked by spend: for "Training runs on cloud compute", the runs.

## Budgets

A budget is an amount for a billing period, set on any of: the installation, a project, a tool, a service, a billing account, a user.

- **Alerts** at 50%, 80% and 100% of the budget by default, and when the forecast for the period passes it. The shares can be changed.
- **At 100%**, the budget's own setting decides: notify only; refuse new starts; or pause running jobs at the next boundary, with a snapshot, and park them.
- **Budgets are health rules** like any other (DSH-17): spend is a signal, so a project can also write its own, such as "one run above $20".
- These replace the separate budget descriptions that existed for projects (CMP-13), studies (TUN-5) and the assistant's hosted models (AST-23). Those requirements stand; this is where they are met.

## Billing settings

| Setting | Content |
|---|---|
| Billing period | The day of the month it starts |
| Currency | One for the installation. Amounts are not converted. |
| Price list | One row per priced thing: service, item (a machine type, storage, a model's tokens in, its tokens out), unit, price, where it came from (fetched or entered by hand), the date it took effect, and when it was last fetched or confirmed. Adjustments for negotiated rates. |
| Price and billing sources | For each provider: whether prices are fetched, whether billed amounts are brought in, the credential used, and when each last succeeded |
| Fixed costs | The fixed costs the team has added, and how each is spread |
| Billing accounts | The accounts that are charged: a name, the service, the account's identifier, which stored credential it uses, and which projects charge to it |
| Budgets | As above |
| Who is told | Who receives budget and spend alerts |
| Who can see | Which roles see the billing dashboard, and how much |

The price list fills itself for providers with a price API, once a compute target or the artifact store uses them. Prices entered by hand are flagged when not confirmed for 90 days, and fetched prices when not refreshed for 7 days.

## Where account details are kept

The product needs credentials for the services that charge: a cloud provider's key, a hosted model provider's key, a storage key. These are secrets (SEC-6). They are kept in a **secret store**, and which store depends on how the product is run.

| How the product is run | Recommended store | Why |
|---|---|---|
| Single machine | The operating system's keychain: Keychain on macOS, Credential Manager on Windows, the Secret Service on Linux desktops | Already there, encrypted, unlocked by the user's own login. Nothing extra to install or trust. |
| Single machine with no desktop session (a headless Linux machine, a container) | An encrypted file, unlocked by a key supplied when the server starts | A keychain is not available without a login session |
| Shared server | An encrypted store kept by the server, with the encryption key held outside the database | Works everywhere, with nothing else to run |
| Shared server in an organisation that already has one | A secret manager built for machines: the cloud provider's own, or a self-hosted vault | Access rules, rotation and its own audit record |

Two things follow from the product being a web application.

- **The browser cannot read the keychain.** The backend server reads it. In single-machine mode that server is on the user's own machine, so "my keychain" is literally true. On a shared server, a user's own key for a hosted model is kept by the server, encrypted and tied to that user, not in that user's keychain.
- **A secret is entered once and never shown again.** Settings show its name, where it is kept, what uses it and when it was last used.

### The kinds of secret

Every credential the product needs to build, train, store and monitor models is held as a secret. Each has a kind, so that the product knows what fields it has, what uses it, how to test it, and the least permission it should carry.

| Kind | Examples | Used by |
|---|---|---|
| Cloud and compute credentials | A Google Cloud service account, an AWS access key or role, a node provider's API key, access to a container cluster, a key to reach a virtual machine | Compute targets |
| Model and artifact storage credentials | Keys for the bucket that holds snapshots, exported models and datasets; a token for a model hub; a login for a container image registry | The artifact store, model loading, environment images |
| Data source credentials | Keys for buckets, databases and warehouses that hold training data | Datasets |
| Hosted model credentials | Keys for Claude and OpenAI, and for any other model reached over the internet | Assistant connections |
| API credentials | Keys and tokens for other services the product calls: source control for pipeline triggers, delivery destinations, webhooks | Pipelines, delivery |
| Monitoring and alert credentials | Tokens for where alerts are sent (email, chat), and for sources of prediction records | Monitoring, drift |
| Price and billing access | A credential that can read a provider's prices, billing export or usage and cost report, and nothing else | Billing |
| General | Anything else, as a named value | Plugins, a project's own use |

A credential for running machines and a credential for reading the bill are kept apart on purpose. The second should not be able to start anything, and the first should not be able to read the organisation's spend.

API tokens that the product itself issues, for scripts and for sending in prediction records (SEC-4), are not secrets in this sense: the product keeps only what it needs to check them.

### Is LastPass appropriate?

Not as the store the product reads from. It is acceptable as the place a person keeps the master copy.

- LastPass is a password manager for people. The product needs to read credentials unattended, when a pipeline starts at two in the morning. That needs a service identity and access rules for machines, which is what a secret manager provides and what a personal vault is not designed for.
- Reading from it would mean the server holding a person's master credentials or a logged-in session, which is a larger thing to protect than the keys it would fetch.
- Its record matters for this purpose: customer vault backups were taken in the breach it disclosed in 2022.

What is reasonable:

- A person keeps the provider key in whatever password manager they use, LastPass included, and pastes it into billing settings once. The product then holds it in its own secret store.
- If a team wants a password manager as the live source, the ones with accounts and tools made for machines are a better fit than LastPass. The plan allows any of them through one generic mechanism (SEC-11, P2): a command the administrator configures that prints the secret. It is not a recommended default.

This is a recommendation to confirm, not a measurement; see design question D30.

## Who sees what

| Role | Sees |
|---|---|
| Administrator | Everything: all projects, accounts, the price list |
| Project administrator | Their project's spend and budgets |
| Editor and viewer | Their own spend, and the estimate for anything they are about to start. Project totals if the project allows it. |

Spend per user is useful and can be sensitive. Whether editors see each other's spend is a project setting.

## Limits to be honest about in the product

- **Estimated, not billed.** Said above, and said on the screen.
- **Only what the product starts.** A machine created outside the product is invisible to it, apart from the orphan check in the health rules.
- **A fetched price is a list price.** Without an adjustment, a team with a discount sees more than it pays. A price entered by hand can simply be wrong. Billed amounts are the check on both.
- **Billed amounts are late.** Today's spend is always an estimate.
- **How a fixed cost is spread is a choice, not a fact.** Two reasonable choices give two different costs for the same run. The dashboard says which is in use.
- **Storage is measured in steps**, not continuously, so short-lived large snapshots can be under-counted.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| BIL-1 | Usage metered for everything that can cost money, each record naming tool, service, project, user and thing | P1 |
| BIL-2 | Prices fetched from providers' APIs where published, entered by hand otherwise; each with its source and dates; adjustments for negotiated rates | P1 |
| BIL-3 | Estimated spend from usage and the price in force; unpriced usage shown as unpriced | P1 |
| BIL-4 | Every figure labelled as an estimate, with what is not included | P1 |
| BIL-5 | An estimate, as a range, before anything that costs is started | P1 |
| BIL-6 | Spend so far and projected total while something runs | P1 |
| BIL-7 | A forecast to the end of the billing period | P1 |
| BIL-8 | A billing dashboard with headline figures | P1 |
| BIL-9 | Stacked bar chart of spend by tool or by service | P1 |
| BIL-10 | Aggregate of hour, day, week, month or year | P1 |
| BIL-11 | Comparison with the previous range | P1 |
| BIL-12 | A table by tool and service at the chosen aggregate | P1 |
| BIL-13 | Filters shared by the chart and the table | P1 |
| BIL-14 | Opening a segment or row to the things that caused it | P1 |
| BIL-15 | Budgets by scope, with alerts and an action at the limit | P1 |
| BIL-16 | Billing settings: period, currency, price list, who is told | P1 |
| BIL-17 | Billing accounts, and which projects charge to each | P1 |
| BIL-18 | Billing visible according to role | P1 |
| BIL-19 | Usage and spend exported; records kept for a set time | P1 |
| BIL-20 | Billed amounts brought in from cloud providers and compared with the estimate | P1 |
| BIL-21 | What a model version cost to produce | P2 |
| BIL-22 | Scheduled spend reports | P2 |
| BIL-23 | Usage and cost reports brought in from hosted model providers | P1 |
| BIL-24 | What the product starts is labelled so billed lines can be matched; unmatched lines shown separately | P1 |
| BIL-25 | Fixed costs added by the team | P1 |
| BIL-26 | The team chooses how each fixed cost is spread: not at all, by use, by shares, or as a rate it sets | P1 |
| SEC-8 | Secrets in the operating system's keychain in single-machine mode | P1 |
| SEC-9 | An encrypted server store on a shared server | P1 |
| SEC-10 | An external secret manager | P2 |
| SEC-11 | A secret fetched by a configured command, for password managers | P2 |
| SEC-12 | For each secret: where it is kept, what uses it, last use; replace and move without display | P1 |
| SEC-13 | Secrets have kinds, covering everything needed to build, train, store and monitor models, each with its own fields and test | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Decided

| Question | Answer | Source |
|---|---|---|
| Where prices come from | The providers' APIs: Google Cloud, AWS, or a node provider that scales | Product owner, 2026-12-12 |
| Which secrets to support | Credentials in general, API credentials, credentials for frontier models reached over the internet, credentials for where models are stored, and whatever is needed to build, train and monitor models | Product owner, 2026-12-12 |
| Which billed amounts are worth bringing in | Cloud providers and internet-based AI providers | Product owner, 2026-12-12 |
| How shared hardware is costed | The team adds it as a fixed cost and does the calculation itself | Product owner, 2026-12-12 |

## Open design points

- Which of Google Cloud, AWS and the node provider is built first, and which node provider. Design question D5.
- How billed lines are matched to runs where a provider's labels do not reach the bill, and what permissions the billing credential needs on each provider. Design question D33.
- Whether hosted model providers offer prices through an API, or only usage and cost after the fact. To be confirmed for each provider when its connection is built.
- Whether the secret stores proposed above are the right ones. The kinds of secret are decided; the stores (keychain, the server's encrypted store, a secret manager later) are still a proposal. Design question D30.
- How often storage is measured.
- Whether spend per user is shown to other editors by default.
- Whether the hour aggregate is worth its storage for longer than 7 days.

## Related

- [02 — Requirements](../scope/02-requirements.md), the BIL group and SEC-8 to SEC-12
- [Health rules and limits](health-rules.md), the spend rules
- [Dashboard design](dashboard.md), for the chart rules this dashboard follows
- [The assistant](assistant.md), for what hosted models cost
- [Prompt and retrieval tuning](prompt-and-retrieval-tuning.md): prompt evaluations and judge models on a hosted provider use tokens, which are estimated before a run and metered like the assistant's (PRM-14)
- [Compression](compression.md): a smaller model costs less to run; the before and after gives the speed to work that out from
- [Stitch prompts](stitch-prompts.md), prompts 51 to 55
- Server component: [billing](../../backend/src/epochmirror/server/billing/README.md)
- Frontend feature: [billing](../../frontend/src/features/billing/README.md)
