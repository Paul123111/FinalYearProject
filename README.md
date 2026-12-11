# Final Year Project

![Demo of game](docs/res/gameplay1.gif)

![Demo of game](docs/res/gameplay2.gif)

Planet Hunter is an online multiplayer game with engine-agnostic game server infrastructure using Kubernetes, Agones, C#, ArgoCD, AWS, and Bash.

- Players can create rooms (which are Agones gameserver pods that have a container running the game) that are orchestrated using Kubernetes and Agones on several Ubuntu Linux servers hosted on AWS. Bash scripts are used to install the required dependencies on the servers, which can be found in the GitOps repo.

- ArgoCD allows for the configuration of number of servers, rooms, and game updates in YAML files without disconnecting currently active players from servers.

- A deterministic algorithm using Perlin noise and cellular automata generates the game world that loops seamlessly. A custom C# Web API connects players to these servers, and a Cloudflare proxy with a cert allows players to securely access the web API.

## Infrastructure Architecture

![Architecture Diagram](docs/res/serverArchitecture.png)

## Poster and report

Poster and report for the project can found in [docs](docs)

## External Links

Youtube video: https://www.youtube.com/watch?v=_RsHWY4MQnc

GitOps repo: https://github.com/Paul123111/FYP-GitOps
