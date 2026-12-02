<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License: MIT][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>DASH Content Steering</h1>

  <p>
    <strong>MPEG-DASH Content Steering server and Kubernetes testbed implementing multi-armed bandit and RL CDN selection strategies.</strong>
  </p>

  <p>
    <a href="#about-the-project">About</a>
    &middot;
    <a href="#built-with">Tech Stack</a>
    &middot;
    <a href="#getting-started">Getting Started</a>
    &middot;
    <a href="#usage">Usage</a>
    &middot;
    <a href="#project-structure">Project Structure</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary><strong>Table of Contents</strong></summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

---

## About The Project

DASH Content Steering implements a FastAPI steering server compliant with the MPEG-DASH Content Steering specification. It dynamically ranks and assigns delivery nodes (`PRIORITY` lists) per client session using eight selectable algorithms: `epsilon_greedy`, `ucb1`, `linucb`, `thompson_sampling`, `ppo_hybrid`, `random`, `round_robin`, and `best`.

The repository includes a Kubernetes (`kind`) deployment with NGINX gateway and delivery nodes, a `dash.js` browser client with real-time telemetry charts, a network condition emulator, and automated Playwright experiment runners (`scripts/run_all.py`) with CSV log aggregation and Matplotlib/Seaborn plotting scripts.

![DASH Content Steering Architecture](assets/content_steering.png)

### Built With

- [![Python][python-shield]][python-url]
- [![FastAPI][fastapi-shield]][fastapi-url]
- [![Kubernetes][k8s-shield]][k8s-url]
- [![Docker][docker-shield]][docker-url]
- [![Playwright][playwright-shield]][playwright-url]
- [![pytest][pytest-shield]][pytest-url]
- [![Ruff][ruff-shield]][ruff-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Getting Started

### Prerequisites

- Python 3.14+ and `uv`
- Docker, `kind`, and `kubectl` (for Kubernetes testbed experiments)

### Installation

```bash
git clone https://github.com/alissonpef/content_steering.git
cd content_steering

# Install dependencies
uv sync --all-extras --dev
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Usage

```bash
# Run the steering server locally (port 30500)
uv run python -m src.steering.server -v

# Serve the dash.js client on http://localhost:8000
uv run python -m http.server 8000 --directory client

# Run unit and integration tests
uv run pytest tests/

# Lint, format check, and type check
uv run ruff check .
uv run ruff format . --check
uv run pyright
```

For Kubernetes cluster setup and full experiment orchestration, see `tasks.py` and `scripts/run_all.py`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Project Structure

```text
├── analysis/               # Log aggregation and Matplotlib/Seaborn plotting scripts
├── assets/                 # Architecture diagram and logo
├── client/                 # dash.js web player and telemetry dashboard
├── config/                 # Strategy and simulation configuration (strategies.json)
├── infra/
│   ├── docker/             # Dockerfiles for steering, gateway, delivery-node, and client
│   ├── k8s/                # Kubernetes manifests, kind config, and NGINX configs
│   └── scripts/            # Cluster setup, teardown, and TLS cert generation scripts
├── scripts/                # Automated experiment runner (run_all.py, experiment_config.yaml)
├── src/steering/
│   ├── strategies/         # Bandit, RL (PPO), and baseline CDN selection strategies
│   ├── config.py           # Runtime and logging configuration
│   ├── context.py          # Client context and movement state
│   ├── dash_parser.py      # MPD manifest parser
│   ├── logging_csv.py      # Experiment telemetry CSV logger
│   ├── monitor.py          # Kubernetes node/pod monitor
│   ├── network_emulator.py # Dynamic network impairment emulator
│   ├── real_latency.py     # Node latency measurement
│   └── server.py           # FastAPI steering server
├── tests/                  # Unit and integration test suites
├── LICENSE.txt             # MIT License
├── pyproject.toml          # Dependencies, Ruff, and Pyright configuration
├── tasks.py                # Local and K8s task runner helpers
└── README.md               # Project documentation
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

Contributions are welcome. Follow the workflow below:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Run tests and linter checks to ensure everything passes
4. Commit your changes (`git commit -m 'feat: add xyz support'`)
5. Push to the branch (`git push origin feature/your-feature`)
6. Open a **Pull Request**

### Contributors

<a href="https://github.com/alissonpef/content_steering/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=alissonpef/content_steering" alt="Project Contributors" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## License

Distributed under the **MIT** License. See [`LICENSE.txt`](LICENSE.txt) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contact

**Álisson Pereira Ferreira**

- Email: [alissonpef@gmail.com](mailto:alissonpef@gmail.com)
- LinkedIn: [linkedin.com/in/alisson-pereira-ferreira](https://www.linkedin.com/in/alisson-pereira-ferreira/)
- GitHub: [@alissonpef](https://github.com/alissonpef)

Repository: [https://github.com/alissonpef/content_steering](https://github.com/alissonpef/content_steering)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

Made with ❤️ by **Alisson Pereira**.

<!-- MARKDOWN SHIELDS & URL REFERENCES -->

[contributors-shield]: https://img.shields.io/github/contributors/alissonpef/content_steering.svg?style=for-the-badge
[contributors-url]: https://github.com/alissonpef/content_steering/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/alissonpef/content_steering.svg?style=for-the-badge
[forks-url]: https://github.com/alissonpef/content_steering/network/members
[stars-shield]: https://img.shields.io/github/stars/alissonpef/content_steering.svg?style=for-the-badge
[stars-url]: https://github.com/alissonpef/content_steering/stargazers
[issues-shield]: https://img.shields.io/github/issues/alissonpef/content_steering.svg?style=for-the-badge
[issues-url]: https://github.com/alissonpef/content_steering/issues
[license-shield]: https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge
[license-url]: LICENSE.txt
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/alisson-pereira-ferreira/
[python-shield]: https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/
[fastapi-shield]: https://img.shields.io/badge/FastAPI-0.136-009688?style=for-the-badge&logo=fastapi&logoColor=white
[fastapi-url]: https://fastapi.tiangolo.com/
[k8s-shield]: https://img.shields.io/badge/Kubernetes-kind-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white
[k8s-url]: https://kubernetes.io/
[docker-shield]: https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white
[docker-url]: https://www.docker.com/
[playwright-shield]: https://img.shields.io/badge/Playwright-1.60-2EAD33?style=for-the-badge&logo=playwright&logoColor=white
[playwright-url]: https://playwright.dev/
[pytest-shield]: https://img.shields.io/badge/pytest-9.x-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white
[pytest-url]: https://docs.pytest.org/
[ruff-shield]: https://img.shields.io/badge/Linter-Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black
[ruff-url]: https://docs.astral.sh/ruff/
