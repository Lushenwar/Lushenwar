## ryan qi

<img src="https://komarev.com/ghpvc/?username=Lushenwar&label=profile%20views&color=0e7490&style=flat-square" alt="profile views" />

software engineer and data science student at the university of waterloo. into infra, ml and backend systems.

[ryanqi.dev](https://ryanqi.dev) · [linkedin](https://www.linkedin.com/in/ryan-qi/) · [email](mailto:r28qi@uwaterloo.ca) · [resume](https://ryanqi.dev/resume.pdf)

### work

|  |  |
| :--- | ---: |
| software developer intern @ **rbc capital markets** | 2027 |
| software engineer intern @ **mon sheong foundation** | 2026 |
| research lead @ **upnxxt** | 2026 |
| flight software @ **waterloo aerial robotics group** | 2025 |

### open source

**[SlateDB #2445](https://github.com/slatedb/slatedb/pull/2445)** · I fixed a panic when the write-ahead log iterator is used again after a failed read. (merged)

**[SlateDB #2447](https://github.com/slatedb/slatedb/pull/2447)** · I fixed snapshot reads silently returning wrong data when a write-ahead log file is missing. (merged)

**[inference-perf #1347](https://github.com/kubernetes-sigs/inference-perf/pull/1347)** · I made requests that time out mid-response show up as timeouts instead of a blank error. (open)

**[Lance #14539](https://github.com/lance-format/lance/pull/14539)** · I sped up half-precision vector search math on ARM CPUs, up to 5.4x on large batches. (open)

### projects

**[secondwind](https://github.com/Lushenwar/secondwind)** · an llm server that survives `kill -9`. if a worker dies mid-reply, another picks up all 16 chats in 375 ms, with no token lost or sent twice.
<br><sub>`pytorch` `kv cache` `fault tolerance`</sub>

**[inference-server](https://github.com/Lushenwar/inference-server)** · an llm inference server written from scratch, with a paged kv cache, continuous batching and a triton attention kernel. about 700 tokens/s with 64 clients on an l4, where serial hugging face gets 31.
<br><sub>`pytorch` `triton` `cuda`</sub>

**[sentinel](https://github.com/Lushenwar/Sentinel)** · when prod breaks at 3am, it names the commit that did it in 13 seconds and writes the postmortem for you.
<br><sub>`fastapi` `rag` `next.js`</sub>

**[ferryman](https://github.com/Lushenwar/Ferryman)** · moves a live postgres database to a new server without a second of downtime, and undoes itself if anything goes wrong.
<br><sub>`go` `logical replication` `docker`</sub>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Lushenwar/Lushenwar/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/Lushenwar/Lushenwar/output/github-contribution-grid-snake.svg" alt="contribution snake" width="100%">
</picture>
