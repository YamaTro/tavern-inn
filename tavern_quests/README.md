# Tavern Quests

Tavern Quests is a companion Gno realm that reads check-ins and active streaks from Tavern Inn. Check in at the Hearth this UTC week, then use **Claim weekly quest** while your Hearth streak is active. Claim once per address per week with a direct wallet call and zero attached coins.

An active Hearth streak of 1–2 days earns 10 Quest Points, 3–6 days earns 15, and 7 or more days earns 20. Consecutive claimed weeks build a separate quest streak. Weeks start Thursdays at 00:00 UTC, measured from the Unix epoch.

The home page shows the latest 10 claims and the top 20 by Quest Points. Open `:guide` for the command-line example. For integrations, read `GetQuestProfile`, `HasClaimedWeek` (latest claim week), `CurrentWeek`, and `Stats`.
