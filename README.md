# A Windows .NET take on payout release check

Confirms the person before a large payout is released. This repo is the Windows .NET version (C#).

A selfie is matched against the account photo and the payout is held until it passes.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Setup

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

Keep the engine files next to the built executable, or the service can't find them.

## Full pipeline

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Rough edges are mine; let me know and I'll patch them.
