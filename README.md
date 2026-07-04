# Kibucu Media Ministry

Frontend for the Kibucu Media Ministry scheduling system — members submit
availability, admins build and publish lineups, everyone can see who's
serving at the next Friday or Sunday service.

## Running it

```
npm install
npm run dev
```

Then open the local URL Vite prints (usually http://localhost:5173).

## Demo accounts

The app runs on mock data — there's no backend. Sign in with any of the
emails below and any password:

- `faith.wanjiru@kibucumedia.org` — member (Sound Engineer)
- `samuel.kiptoo@kibucumedia.org` — admin (Media Coordinator)

## Structure

```
src/
  components/   Sidebar, StatusPill — shared across pages
  pages/        Login, Dashboard, Availability, Services, Lineup, Admin
  context/      AppContext — session, services, availability, lineups
  data/         mock members / services / availability / lineups
  utils/        date formatting and sorting helpers
  styles/       design tokens + shared layout classes
```

State lives in `AppContext` for this build. Swapping the mock data calls
(`login`, `setAvailability`, `assignRole`, `addService`, ...) for real API
calls is the only change needed to connect a backend — no page needs to
change shape.
# Kibabii-media-frontend
