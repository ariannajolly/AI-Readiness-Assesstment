# Database Setup: AI Readiness Assessment

This guide turns the assessment into a small end-to-end data pipeline. Every completed assessment can be saved as an **anonymized** record in a Supabase (PostgreSQL) database that only you can read. From there you can analyze it in SQL and visualize it in Power BI or Tableau.

Nothing here is required for the tool to work. If you skip it, the assessment still runs perfectly and simply saves nothing.

---

## What gets collected

Each saved record contains only:

- A random session id (no link to a person or device)
- The five dimension scores and the total readiness score
- The readiness level
- Optional, voluntary context: industry, organization size, and respondent role

No names, no email, no organization name, no IP-linked identity. The organization name you type at the start stays in the browser and is **never** sent to the database.

---

## Step 1: Create the table

In your Supabase project, open **SQL Editor** and run this:

```sql
create table if not exists public.assessment_responses (
  id               uuid primary key default gen_random_uuid(),
  created_at       timestamptz not null default now(),
  session_id       text,
  total_score      integer,
  readiness_level  text,
  data_score       integer,
  culture_score    integer,
  leadership_score integer,
  workforce_score  integer,
  governance_score integer,
  industry         text,
  org_size         text,
  respondent_role  text
);
```

---

## Step 2: Turn on Row Level Security

This is the part that keeps your data private. We allow the public webpage to **insert** rows (using the anon public key), but we allow **reads** only for you, signed in.

```sql
-- Turn on Row Level Security for the table
alter table public.assessment_responses enable row level security;

-- Allow anyone (the anonymous browser) to INSERT a response
create policy "anon can insert responses"
  on public.assessment_responses
  for insert
  to anon
  with check (true);

-- Allow only signed-in users (you) to READ responses
create policy "authenticated can read responses"
  on public.assessment_responses
  for select
  to authenticated
  using (true);
```

With this in place:
- The browser can add new responses but cannot read, edit, or delete anything.
- Only you, signed into Supabase (or an authenticated tool), can read the data.

---

## Step 3: Paste your keys into the tool

Open `index.html` and find this block near the top of the `<script>` section:

```js
const SUPABASE_URL      = ''; // PASTE HERE  ·  e.g. https://abcdefghijkl.supabase.co
const SUPABASE_ANON_KEY = ''; // PASTE HERE  ·  your project's anon public key
const SUPABASE_TABLE    = 'assessment_responses';
```

In Supabase, go to **Project Settings → API**, then copy:
- **Project URL** into `SUPABASE_URL`
- **anon public** key into `SUPABASE_ANON_KEY`

Save the file and re-upload it to GitHub. That is it.

> **On the anon key:** it is designed to be public and safe to ship in a webpage. It can only do what your Row Level Security policies allow, which here is "insert a response, nothing else." Never paste the `service_role` key into the webpage; that one is private.

If either field is left blank, the tool quietly skips saving and works exactly as before.

---

## Step 4: Analysis queries

Run any of these in the Supabase **SQL Editor** once responses start coming in.

**Readiness level distribution**

```sql
select readiness_level, count(*) as responses
from public.assessment_responses
group by readiness_level
order by responses desc;
```

**Average total and dimension scores by industry**

```sql
select
  coalesce(industry, 'Not specified') as industry,
  count(*)                            as responses,
  round(avg(total_score))            as avg_total,
  round(avg(data_score))             as avg_data,
  round(avg(culture_score))          as avg_culture,
  round(avg(leadership_score))       as avg_leadership,
  round(avg(workforce_score))        as avg_workforce,
  round(avg(governance_score))       as avg_governance
from public.assessment_responses
group by industry
order by responses desc;
```

**Weakest dimension across all responses**

```sql
select dimension, round(avg(score)) as avg_score
from (
  select 'Data Infrastructure'    as dimension, data_score       as score from public.assessment_responses
  union all select 'Decision Culture',          culture_score              from public.assessment_responses
  union all select 'Leadership Alignment',      leadership_score           from public.assessment_responses
  union all select 'Workforce Preparedness',    workforce_score            from public.assessment_responses
  union all select 'Governance and Ethics',     governance_score           from public.assessment_responses
) t
group by dimension
order by avg_score asc;
```

**Response trend over time (by week)**

```sql
select
  date_trunc('week', created_at)::date as week,
  count(*)                             as responses,
  round(avg(total_score))             as avg_total
from public.assessment_responses
group by week
order by week;
```

**Breakdown by organization size**

```sql
select
  coalesce(org_size, 'Not specified') as org_size,
  count(*)                            as responses,
  round(avg(total_score))            as avg_total
from public.assessment_responses
group by org_size
order by responses desc;
```

---

## Step 5: Connect to Power BI

You can pull the live data straight into Power BI Desktop using the PostgreSQL connector.

1. In Supabase, open **Project Settings → Database**. Note your connection info. Use the **Session pooler** or direct connection details:
   - **Host:** `db.<your-project-ref>.supabase.co` (or the pooler host shown in the dashboard)
   - **Port:** `5432` (or `6543` for the pooler)
   - **Database:** `postgres`
   - **User:** `postgres` (or the pooler user shown)
   - **Password:** your database password (set in the same Database settings page)

2. In **Power BI Desktop**, choose **Get Data → PostgreSQL database**.

3. Enter the **Host** and **Database** (`postgres`). Under Data Connectivity mode, **Import** is the simplest start.

4. When prompted, enter the **User** and **Password** from step 1. If you see an SSL or encryption prompt, leave encryption enabled.

5. In the Navigator, expand the `public` schema and select **assessment_responses**, then **Load**.

6. Build visuals, for example:
   - A card for total responses and average readiness score
   - A bar chart of average score by industry
   - A column chart of the five dimension averages to mirror the radar chart
   - A line chart of responses over time
   - A donut of readiness level distribution

To refresh, click **Refresh** in Power BI. To publish a shareable report, use **Publish** to the Power BI service.

> **Tableau note:** the same PostgreSQL connection details work with Tableau's PostgreSQL connector if you prefer a public Tableau Public link later.

---

## Privacy summary

| Concern | How it is handled |
|---------|-------------------|
| Personal identity | Never collected. No names, email, or organization name reaches the database. |
| Who can read the data | Only you, via an authenticated Supabase session. Row Level Security blocks public reads. |
| Who can write data | The public page can insert responses and nothing else. |
| Optional context | Industry, size, and role are voluntary and default to "Prefer not to say." |
| If keys are missing | The tool saves nothing and works normally. The database call never blocks the user. |
