# aftershock-miner

`aftershock-miner` is the traffic miner for [Aftershock](https://getaftershock.com), the incident-rehearsal platform. It runs next to your nginx servers and reads the access log as it grows. Every few minutes it turns the new lines into a **traffic profile**: request rates, route mix, latency percentiles and visitor journeys. It sends that profile to your Aftershock workspace, where you can turn any past window into a load-test scenario.

The miner never sends a log line. It does all the parsing on your host and uploads aggregates only.

This repository holds the releases only. The source is in Aftershock's private repository; each release says which commit it was built from.

## What it sends and what it never sends

It makes three kinds of calls, all outbound HTTPS to your workspace (`https://<tenant>.getaftershock.com`) and all JSON. It never accepts inbound connections.

| Call | When | Contents |
|---|---|---|
| Enrollment | Once, at `enroll` | The one-time token, this host's hostname, the miner's version, OS and CPU architecture |
| Heartbeat | Once at start, then every minute | The source name, hostname, version, the miner's own CPU % and memory, how many bytes it is behind the log, lines read, the time of the last upload, the last error message, and bytes skipped |
| Traffic profile | Every interval (5 minutes by default), gzip-compressed | The aggregates below |

A traffic profile (schema `aftershock.traffic/v0`) contains:

- requests and 5xx errors per minute;
- p50 and p95 latency per minute, if your log format has `$request_time`, and only for minutes with at least 5 requests;
- the top 15 routes as templates (`/item/{id}`) with their requests per minute; every other route is summed into one series;
- journeys, meaning request sequences seen in **at least 5 distinct sessions**: each step's method, path, route, think time and usual error status, plus how many journeys started each minute;
- the `$host` values seen, the safety policy (replayed methods, your deny list), and for routes with numeric IDs, the lowest and highest ID seen.

It **never** sends, logs or writes to disk:

- raw log lines or individual requests;
- IP addresses, user agents, cookies or session keys (they are used in memory to group requests into sessions, then dropped);
- query strings or request bodies;
- paths or journeys seen in fewer than 5 sessions (k-anonymity), which keeps out one-off URLs such as password-reset links.

The only file the miner writes is `/var/lib/aftershock-miner/state.json`, which holds how far each log has been read: an inode number and a byte offset per file.

## Overhead

- It reads only new bytes, once.
- It holds one batch of parsed requests in memory, then frees it.
- systemd caps it at `Nice=10`, `CPUQuota=20%` and `MemoryMax=256M`.
- At 1,000 requests/s it uses about 2% of one core on average.
- Each heartbeat reports CPU, memory and lag, and your source page shows them.
- It never updates itself. The source page says when a newer version exists.

## Log format

The miner reads nginx's default `combined` format, but `combined` has no request timing, so your traffic view shows no latency and sessions are keyed by IP address and user agent. For the full view, add this format next to your existing one and point `access_log` at it:

```nginx
log_format aftershock '$time_iso8601 $msec $request_id $remote_addr '
                      '"$request_method $uri $server_protocol" $status '
                      '$body_bytes_sent $request_time $upstream_response_time '
                      '$upstream_addr "$http_user_agent" "$cookie_csrftoken" '
                      '"$http_x_user_id" $host';
access_log /var/log/nginx/access.log aftershock;
```

`$uri` leaves out the query string. Then choose **Recommended (aftershock)** on the source page in Aftershock; the miner picks up the change within a minute. If your session cookie has another name, put it in place of `$cookie_csrftoken` and choose **My own log_format** instead, pasting the string. Any other `log_format` works the same way.

## Install

Your Aftershock source page shows both options with the version, the checksum and a one-time token filled in. The token works once and expires in 24 hours. If it was shown somewhere it shouldn't have been, revoke it on the source page.

Requirements:

- Linux on amd64 (x86_64) or arm64 (aarch64), with systemd;
- outbound HTTPS to your workspace;
- read access to the nginx log. On Debian and Ubuntu the service gets this through the `adm` group.

### Option 1: three steps

```bash
# 1. Download the miner and check it against the published checksum
curl -fsSLO https://github.com/Aftershock-Systems/aftershock-miner/releases/download/v0.1.0/aftershock-miner_0.1.0_linux_amd64.tar.gz
echo "<sha256 from SHA256SUMS>  aftershock-miner_0.1.0_linux_amd64.tar.gz" | sha256sum -c -
sudo tar -xzf aftershock-miner_0.1.0_linux_amd64.tar.gz -C /usr/local/bin aftershock-miner

# 2. Enroll this source
sudo aftershock-miner enroll --server https://<tenant>.getaftershock.com --token <one-time-token>

# 3. Start it
sudo systemctl enable --now aftershock-miner
```

`enroll` exchanges the token for the source's credential and settings, and then:

- writes `/etc/aftershock/miner.yaml` (owner root:aftershock-miner, mode 0640);
- creates the `aftershock-miner` system user if it is missing;
- installs `/etc/systemd/system/aftershock-miner.service`.

To serve another source on the same host, for example a second log file, run `enroll` again with that source's token. It adds the source to the existing configuration.

On containers and hosts without systemd, `enroll --no-system` only writes the configuration. Run `aftershock-miner run --config <path> --state-dir <dir>` under your own supervisor.

### Option 2: one command

```bash
curl -fsSL https://github.com/Aftershock-Systems/aftershock-miner/releases/download/v0.1.0/install.sh \
  | sudo sh -s -- --server https://<tenant>.getaftershock.com --token <one-time-token>
```

This runs the same three steps. Each release's `install.sh` has that release's version and checksums written into it, and it checks the download before extracting it. It prints each step before running it, stops at the first one that fails, and ends with a list of every file it created. Read it first, or add `--dry-run` to print the steps without changing anything.

## Check it

```bash
sudo aftershock-miner status        # sources, log files and how far each one is uploaded
journalctl -u aftershock-miner      # what it did each cycle
```

## Uninstall

```bash
sudo aftershock-miner uninstall
sudo userdel aftershock-miner && sudo rm /usr/local/bin/aftershock-miner
```

`uninstall` stops and disables the service, then removes the unit, `/etc/aftershock/miner.yaml` and `/var/lib/aftershock-miner`. It leaves the user and the binary in place, and prints the second line above. Then revoke the source's credential on the source page.

## Verify a release

Each release has a `SHA256SUMS` file covering both tarballs and `install.sh`:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```
