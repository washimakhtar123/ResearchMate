# Resource inventory and sizing plan

| Resource | Information to collect | Decision it informs |
| --- | --- | --- |
| Development workstation | Available CPU, memory, free storage, OS and permissions | Local builds, extraction and representative tests |
| Inference host | Model footprint, batch memory, accelerator availability and provisioning time | Local embedding size and concurrency |
| Render worker | Peak frame buffer, media encoding time, scratch capacity and fonts | Resolution, parallelism and queue admission |
| Hosted environment | Network limits, secrets, monitoring, backup and restore support | Local demonstration versus cloud deployment |
| Software and services | Runtime compatibility, licences, service terms, identity and test environments | Dependency approval and adapter selection |
| People and corpus | Available review time, permitted papers and independent labels | Evaluation scope and reproducibility |

Approximate uncompressed vector bytes by multiplying chunk count, embedding dimension and bytes per component. Add index overhead measured later. Size durable files as the sum of originals, exports, audio, final videos and retained revisions. Provision scratch space separately for the maximum concurrent jobs and allow for cleanup failures. Benchmark actual use before choosing hardware or a storage tier.
