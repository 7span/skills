# Folder structure

```
supabase/
├── config.toml                # Project config: ports, auth settings, enabled extensions
├── migrations/                # One timestamped SQL file per schema change, in apply order
│   ├── 20260101000000_init.sql
│   └── 20260215093000_add_orders_table.sql
├── seed.sql    
├── functions/         
│   ├── _shared/               # Code shared across functions (auth helpers, types, Supabase client factory)
│   │   ├── config.ts          # Single place that reads Deno.env.get(...); everything else imports from here
│   │   ├── supabase-client.ts
│   │   └── send-email.ts      # Owns the email provider call + the Eta instance; renders whatever template path it's given
│   ├── send-welcome-email/
│   │   ├── index.ts           # Calls send-email with templates/welcome.eta + data
│   │   └── templates/
│   │       └── welcome.eta
│   └── stripe-webhook/
│       └── index.ts
```