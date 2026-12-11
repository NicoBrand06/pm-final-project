# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A dispatcher who runs live routes from the RouteLogic board and handles exceptions as they happen.
- **Goal, what is this user ultimately trying to achieve?:** Get a reroute or reassignment to the right driver while it still matters, so the delivery stays on time.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** They reroute a driver around a live exception, but the change takes 10 to 15 minutes to reach the driver's app, with no push notification (UXR-02, BUG-2044). By then the driver has already gone the wrong way. Driver statuses also lag 20 to 60 minutes (BUG-2072), so the dispatcher moves to calls and WhatsApp.
- **External tools, the outside platforms or tools the user is forced to use:** phone calls, WhatsApp (a group chat or direct messages to drivers), and their own memory or notes to track who was told what. The RouteLogic board ends up as a record they fill in after the fact.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. An exception hits, like a road closure, a failed stop or a driver running late. The dispatcher spots it on a board that may already be 20 to 60 minutes stale (BUG-2072).
2. They make the reroute or reassignment in RouteLogic anyway, because it's still the official record.
3. They don't trust it to arrive (8 to 15 minutes, no push, per UXR-02 and BUG-2044), so they call or WhatsApp the driver with the same change.
4. They wait for the driver to confirm by voice or text, since the board won't show the driver's status in time.
- **Core frustration, the exact moment the process feels most “broken”:** once the team treats WhatsApp as "the real system" (UXR-02), the data in RouteLogic becomes incomplete and late. But the admin and reporting core is the reason buyers purchased the product in the first place (Executive Summary). So the workaround quietly empties out the exact value the buyer pays for. When the regional manager looks at renewal, they're paying enterprise prices for a reporting tool fed by a group chat. That's what makes a leaner rival look good (UXR-10).
- **The evidence, a specific quote or behavior from the research that proves this:** "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (UXR-02, fleet dispatcher)

"A stop shows 'in progress' when it was delivered an hour ago. I can't trust the board." (UXR-09, night-shift dispatcher)
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** [journey-map.html](journey-map.html) (future-state journey, 4 stages)
