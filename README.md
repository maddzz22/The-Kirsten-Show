# The Kristen Show

A browser-based birthday party game starter.

## Current build
- Host screen creates a five-character room code.
- Players join from phones using the same site and room code.
- Six rounds / 36 prompts, 30-second answer timer, 20-second vote timer.
- Host controls each phase: reveal, open voting, end voting, next question.
- Final-round votes are worth double.

## Important setup note
This starter uses Supabase Realtime Broadcast. Create a free Supabase project, then paste the Project URL and public anon/publishable key into the host screen. Share those same two values with players when they join. Never use or share the service-role key.

This is an early playable starter, not a finished production app. It currently needs a few improvements before party night: player-side connection should be simplified so guests do not have to paste the Supabase settings, timer synchronization and reconnect handling should be strengthened, and host-side vote results should be displayed more clearly.
