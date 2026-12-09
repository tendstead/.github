# The Tendstead Garden

Tendstead is my garden of self-hosted tools for everyday life. Pick the tools that fit your home, run them on your own hardware, and connect them when it helps. The projects are at different stages, from early apps you can try to ideas I’d like to grow.

## How the tools fit together

Solid lines show integrations implemented in the apps, including Gather’s development version. Dashed lines show planned connections. The external tools and services are used by the apps they connect to.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 20
    rankSpacing: 30
    padding: 8
---
flowchart TB
    accTitle: Tendstead apps and their external dependencies
    accDescr: Household, media, and games apps with solid lines for implemented connections and dashed lines for planned connections.
    subgraph household["Household"]
        direction TB
        Shopping["Shopping List"] -. "product categorization" .-> Vision["Vision Bill"]
        Roadbook["Roadbook"] -. "vehicle receipt analysis" .-> Vision
        Vision -->|"reads receipt photos"| AI(["Ollama or compatible AI endpoint"])
    end

    subgraph media["Media"]
        direction TB
        Lookout["Lookout"] -->|"checks inventory"| Library(["Jellyfin, Plex, or SFTP"])
        Lookout -->|"release schedules"| TVmaze(["TVmaze"])
        Lookout -. "queues missing episodes" .-> Gather["Gather · in development"]
        Gather -->|"download tools"| Tools(["yt-dlp and FFmpeg"])
        Tools -->|"fetch video from"| Source(["Public video sources"])
    end

    subgraph games["Games"]
        direction TB
        Arcade["Arcade · planned"] -. "catalogues owned games" .-> NAS(["NAS game storage"])
    end

    household ~~~ media ~~~ games
```

## Explore the tools

- [**Vision Bill**](https://github.com/tendstead/vision-bill "Extracts items from receipt photos and helps you review spending.") — Turn receipt photos into searchable purchases.
- [**Shopping List**](https://github.com/tendstead/shopping-list "Shares a reusable shopping checklist and keeps a record of completed trips.") — Share a reusable shopping checklist with your household.
- [**Roadbook**](https://github.com/tendstead/roadbook "Tracks vehicle fuel, maintenance, repairs, and running costs.") — Keep a log of your vehicle’s fuel, maintenance, and costs.
- [**Lookout**](https://github.com/tendstead/lookout "Shows what films and series you have across media servers and tracks upcoming episodes.") — Browse films and series across servers in one place.
- [**Gather**](https://github.com/tendstead/gather "Queues downloads from supported public video sources.") · In development — Download videos from supported public sources.
- [**Arcade**](https://github.com/tendstead/arcade "Planned self-hosted catalogue for PC games you own.") · Planned — Browse your own PC game collection stored on a NAS.
