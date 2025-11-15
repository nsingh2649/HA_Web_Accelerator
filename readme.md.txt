# High Availability Web Accelerator

This repository contains:

- **Varnish configuration** for multi-layer caching
- **Batch scripts** for cache warming
- **Memcache cleanup scripts**
- **Prometheus & Grafana monitoring configs**
- **Documentation** (Markdown/PDF)
- **Architecture diagrams**

## Usage

1. Set up the Varnish backend with the provided VCL.
2. Deploy batch servers and run `cache_worker.py`.
3. Use Memcache for storing pre-rendered HTML.
4. Configure Prometheus and Grafana using provided dashboards.
