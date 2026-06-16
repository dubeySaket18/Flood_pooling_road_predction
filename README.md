Imagine driving through a mountain town like Manali during a heavy monsoon. Standard GPS apps (like normal Google Maps) have one blind spot: they only care about saving you a few meters of distance or a couple of minutes of time. They don't know that the short, flat road down by the river is currently turning into a massive flood pool.

GeoPath-AI is a smart routing engine built to fix this. Instead of looking blindly at distance, it combines real-world street maps with topographic elevation data.
I wrote a custom physics-based formula that plays a clever mathematical trick on the pathfinding algorithm:

The engine scans every street and checks its elevation and slope.

If a road sits flat down in the valley floor where rainwater naturally accumulates, our formula hits that road with a massive penalty, making it look artificially huge to the computer's brain (e.g., a 2-kilometer flooded road suddenly looks 50 kilometers long).

Because the computer always looks for the "shortest" available choice, it freaks out at the penalized valley road and actively redirects the driver up onto the safer, well-drained mountain slopes.
When testing this across the full length of Manali, the model actually discovered a major civil engineering problem: because mountain geography is so tight, alternative parallel highways don't always exist. By showing where routes are forced to overlap despite the hazard penalties, this project mathematically proves exactly where a city's infrastructure lacks backup options—making it a highly useful tool for urban planners designing climate-resilient cities.
