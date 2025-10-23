# Film Location Services

Blockchain solution designed to streamline location scouting operations for film production companies. This contract manages location databases, permit applications, production logistics, and fee negotiations through transparent on-chain records.

## What It Does

Location scouts can add properties to the database with availability status, property types, and hourly rates. Productions link to specific locations through unique IDs, creating associations for permits, logistics, and negotiations. The fee negotiation function calculates total costs automatically based on negotiated daily rates and shoot duration.

Permit coordination tracks application dates and approval workflows, while logistics setup captures crew requirements, equipment needs, parking allocations, and power infrastructure. Everything connects through location-production pairs using composite keys.

## Technical Implementation

Used separate maps for locations, permits, logistics, and negotiations rather than nested data structures. This allows independent updates to each aspect without touching unrelated data. Fee calculations happen in-contract using multiplication of rates and days - keeps the math transparent and verifiable on-chain.
