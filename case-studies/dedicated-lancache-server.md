# Dedicated LanCache Server — Bare-Metal Deployment

## Project overview

I built a dedicated bare-metal LanCache server to keep supported game and software downloads closer to the local network and reduce repeated upstream downloads.

The server ran **CentOS 8** and used the official [LanCache Docker Compose stack](https://github.com/lancachenet/docker-compose). The workflow was to clone the compose repository, configure the local `.env`, and start the stack with Docker Compose.

The network integration is DNS-based: clients use the LanCache DNS service for name resolution. Supported cache-domain lookups resolve to the cache host; other queries are forwarded to the configured upstream resolver.

This page documents the hardware layout and deployment approach. It does not publish the original server IP, DNS settings, environment file, router configuration, customer details or operational identifiers.

## Bare-metal hardware

| Component | Deployed specification |
|---|---|
| Deployment type | Dedicated bare-metal server |
| Operating system | CentOS 8 |
| Network uplink | 2 × 10 GbE links in an LACP port-channel |
| Operating system drive | 512 GB NVMe SSD |
| Cache storage | 16 × 4 TB SSD |
| Raw cache-drive capacity | 64 TB before RAID/filesystem overhead |
| Storage arrangement | Hot-swap SSD bays with RAID |
| RAID level | Intentionally not disclosed |
| Memory | 128 GB RAM |

The cache SSDs were separate from the NVMe operating-system drive. The 64 TB figure is raw installed capacity, not confirmed usable filesystem capacity. The RAID implementation is intentionally not disclosed. Usable space therefore is not stated.

## Deployment workflow

```bash
git clone https://github.com/lancachenet/docker-compose lancache
cd lancache
nano .env
sudo docker compose up -d
```

The `.env` file is environment-specific and must be configured before starting the containers. The upstream project requires the cache host address and DNS bind address. The cache storage root and cache size should also match the mounted RAID-backed filesystem.

No real `.env` file, IP address, mount path, DNS resolver or secret is included in this portfolio.

## Storage and capacity planning

The upstream compose stack uses a cache root for persistent cache data and logs. Its documentation recommends placing this on a separate partition or separate storage devices from the system root where practical. The server's operating system was CentOS 8.

For this server design:

1. Keep the operating system on the 512 GB NVMe device.
2. Present the RAID-backed SSD volume to the host using the chosen RAID controller/software RAID arrangement.
3. Mount the resulting filesystem at a stable host path.
4. Set `CACHE_ROOT` to that path.
5. Set `CACHE_DISK_SIZE` below usable filesystem capacity, leaving room for filesystem overhead and free-space protection.
6. Set `MIN_FREE_DISK` so cache pruning begins before the filesystem is exhausted.
7. Size `CACHE_INDEX_SIZE` according to configured cache capacity and the upstream project's current guidance.

Do not set the cache limit to the raw 64 TB drive total. The RAID level was not recorded, so actual usable cache capacity cannot be stated.

## DNS and router integration

The deployment included a custom LanCache DNS setup, including editing DNS A records to point supported cache-domain answers to the cache service address. The exact records, hostnames and addresses are intentionally omitted.

The intended client-side integration is DNS-based:

- Provide the LanCache DNS service address to clients through the network's DHCP/DNS configuration.
- The LanCache DNS service returns the cache host address for supported cache domains.
- Non-matching DNS requests are forwarded to the configured upstream resolver.
- Clients then connect to the cache service when requested content is supported and available.

The router/DHCP configuration should direct clients to use the LanCache DNS service for name resolution; it should not redirect all client traffic to the cache server. Normal routing remains in place for other destinations.

Before enabling this network-wide, validate DNS reachability, upstream DNS forwarding, cache host reachability, TCP 80/443 access to the cache service, and normal resolution for non-cached domains. Avoid creating a DNS loop by pointing the cache's upstream resolver back to itself.

## Operations and verification

Useful checks for a Docker-based deployment include:

```bash
docker compose ps
docker compose logs --tail=100
docker compose logs -f dns
docker compose logs -f monolithic
docker compose config
df -h
lsblk
```

Use the service names in the compose file version actually deployed. The upstream compose project currently defines DNS and monolithic cache services; names and deployment details can change, so check the repository revision being used.

Suggested operational checks:

- Confirm the RAID virtual disk/array is healthy using the relevant controller or software RAID tools.
- Confirm both 10 GbE member links and the LACP port-channel are up, correctly bundled and free of errors.
- Monitor SSD health, temperature, wear indicators and predictive failure alerts.
- Monitor filesystem capacity and inode usage.
- Confirm the cache root is mounted before starting containers.
- Check container health, restart behavior and logs after host reboot.
- Verify cached and non-cached DNS responses from a client.
- Confirm cache hits and misses using available logs/metrics.
- Test that clients can still reach non-cached services normally.

## Design considerations

- **Separate OS and cache storage:** keeps the operating-system volume independent of the large cache data volume.
- **Redundant high-speed uplinks:** two 10 GbE links were combined using LACP. The aggregate link capacity is nominally 20 Gbps, subject to switch configuration, hashing distribution and link health; a single flow is not guaranteed to reach 20 Gbps.
- **High memory capacity:** 128 GB RAM provides memory headroom for the host and filesystem page cache; actual performance still depends on workload, storage, network and software configuration.
- **Hot-swap storage:** supports serviceable drive replacement when the chassis/controller and RAID arrangement are designed for it. Hot-swap capability does not remove the need for tested rebuild and recovery procedures.
- **RAID is not a backup:** RAID does not protect against deletion, corruption, controller failure, ransomware or site loss.
- **Capacity must be measured after RAID:** configure LanCache limits from the mounted filesystem, not the sum of drive labels.

## Source and validation boundary

- **Experience type:** Bare-metal infrastructure deployment I built.
- **Software reference:** Official LanCache Docker Compose repository.
- **Hardware:** Specifications listed above were supplied for this project.
- **RAID level:** Intentionally not disclosed.
- **Usable cache capacity:** Not stated because the RAID layout is private.
- **Exact RAID controller, filesystem, mount point, IP plan, DNS A records and compose revision:** Not recorded in this public summary.
- **Operating system:** CentOS 8.
- **Network:** 2 × 10 GbE LACP uplink.
- **Live validation:** No current server or router was accessed during preparation of this portfolio page.
- **Configuration status:** This page records the supplied deployment workflow; it is not a complete reproducible build or a tested configuration export.

## Upstream references

- [LanCache Docker Compose](https://github.com/lancachenet/docker-compose)
- [LanCache documentation](https://lancache.net/docs/)

---

The deployment experience described here is mine. Some wording and documentation structure may have AI assistance. I review the published content and do not present unverified details as facts.
