See also [[cloud]]...

**[Dashboard↗](https://dash.cloudflare.com/)**

## Intro

Concepts https://developers.cloudflare.com/fundamentals/
- domain: ideally managed by cloudflare
- workers platform: the name of the overall **platform** = "A serverless platform for building, deploying, and scaling apps across Cloudflare's global network with a single command — no infrastructure to manage, no complex configuration" https://developers.cloudflare.com/workers/
  * worker: automatically provisioned geographically close to where it is first requested, starts up quickly when needed, and shuts down when idle. You can have millions of them around the world.
  * wrangler: A command line tool for building Cloudflare Workers https://developers.cloudflare.com/workers/wrangler/
  * Storage
    * Durable Objects: Scalable stateful storage for real-time coordination.
    * D1: Serverless SQL database built for fast, global queries.
    * KV: Low-latency key-value storage for fast, edge-cached reads.
    * Queues: Guaranteed delivery with no charges for egress bandwidth.
    * Hyperdrive: Connect to your external database with accelerated queries, cached at the edge.
  * Compute
    * Workers AI: Machine learning models powered by serverless GPUs.
    * Workflows: Durable, long-running operations with automatic retries.
    * Vectorize: Vector database for AI-powered semantic search.
    * R2: Zero-egress object storage for cost-efficient data access.
    * Browser Rendering: Programmatic serverless browser instances.
  * Media
    * Cache / CDN: Global caching for high-performance, low-latency delivery.
    * Images: Streamlined image infrastructure from a single API.
- Cloudflare Access: https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/
- Durable objects = very special concept
  - concepts: is a **singleton**, having **async blocking "gates" when accessing storage**, in-memory temporary persistence, eviction, hibernation
  - https://developers.cloudflare.com/durable-objects/
  - https://developers.cloudflare.com/durable-objects/what-are-durable-objects/
  - https://developers.cloudflare.com/durable-objects/reference/in-memory-state/
  - live chat demo https://github.com/cloudflare/workers-chat-demo/
  - 2021/08 https://blog.cloudflare.com/durable-objects-easy-fast-correct-choose-three/
  - 2020/09 https://blog.cloudflare.com/introducing-workers-durable-objects/
  - https://where.durableobjects.live/

### References

* reference architectures https://developers.cloudflare.com/reference-architecture/
* news https://blog.cloudflare.com/
* https://developers.cloudflare.com/


## tosort

https://www.cloudflare.com/always-online/