# Grassfed Setter Calendars

Static page that embeds all four closer Calendly booking calendars for setters.

## Layout

- Top row (priority): Colin, then Matthew
- Bottom row (stack only): Calendar 3 (Triple), Calendar 4 (Quadruple)

## Deploy

From this directory, with a Vercel token that has access to the grassfed team:

```
vercel --yes --prod
```

Create a new project named `grassfed-setter-calendars`. Do not link this folder to an existing project.

The current box `VERCEL_TOKEN` authenticates as user `bigscho` but cannot see the grassfed team (SAML re-auth required). Re-authorize or replace that token, then rerun the command above.
