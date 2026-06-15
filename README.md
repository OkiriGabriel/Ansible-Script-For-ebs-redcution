# ebs-reducer


![License](https://img.shields.io/badge/License-MIT-green)
![Bash](https://img.shields.io/badge/Bash-Script-121011?logo=gnubash&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Automation-EE0000?logo=ansible&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EBS-FF9900?logo=amazonaws&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20EC2-blue)

Tools for reducing (shrinking) AWS EBS volumes on Linux and Windows EC2 instances — with minimal downtime.

> AWS lets you grow EBS volumes in seconds. Shrinking them requires migrating data to a new, smaller volume. These scripts automate that process safely, with only a brief service restart as actual downtime.

---

## How it works

The pipeline runs in 5 phases:

| Phase | What happens | Downtime? |
|---|---|---|
| 1 — Snapshot | Snapshot existing volume | None |
| 2 — Create | Create new smaller gp3 volume | None |
| 3 — Format | Attach and format new volume | None |
| 4 — Bulk copy | rsync all data to new volume | None — service keeps running |
| 5 — Swap | Delta rsync, unmount old, mount new, start service | **2–15 minutes** |

The only downtime is the final mount swap. Everything else runs while the service is live.

---

## Files

| File | What it does |
|---|---|
| `ebs_reducer_linux.sh` | Bash script — SSH + SSM, runs the full 5-phase pipeline |
| `ansible-linux-ebs.yml` | Ansible playbook — same pipeline, preferred for AWX/Tower |
| `LINUX.yml` | Ansible audit playbook — collects disk usage, generates reduction recommendations |
| `discovery.sh` | Discovers all running EC2 instances and their volumes |

---

## Requirements

- AWS CLI configured with appropriate credentials
- SSM Agent running on target instances (for `ebs_reducer_linux.sh`)
- SSH access to instances (for `ansible-linux-ebs.yml`)
- Python 3 (for SSM JSON encoding in the bash script)
- Ansible + `amazon.aws` collection (for the Ansible version)

### IAM permissions needed

```json
{
  "Effect": "Allow",
  "Action": [
    "ec2:DescribeInstances",
    "ec2:DescribeVolumes",
    "ec2:DescribeSnapshots",
    "ec2:CreateSnapshot",
    "ec2:CreateVolume",
    "ec2:AttachVolume",
    "ec2:DetachVolume",
    "ssm:SendCommand",
    "ssm:GetCommandInvocation",
    "s3:PutObject"
  ],
  "Resource": "*"
}
```

---

## Quick start

### 1. Discover your instances

```bash
bash discovery.sh
```

Outputs a CSV of all running instances with disk usage and recommended new sizes.

### 2. Audit Linux volumes

```bash
# All hosts
ansible-playbook LINUX.yml -i inventory/hosts

# Single host
ansible-playbook LINUX.yml -i inventory/hosts -e "ebs_host_limit=10.0.1.25"
```

Review the generated CSV. Filter for `worth_reducing = YES` and `volume_role = data`.

### 3. Configure servers to process

Edit the `SERVERS` array in `ebs_reducer_linux.sh` (or `ebs_volume_map` in `ansible-linux-ebs.yml`):

```bash
# Format: "INSTANCE_ID|OLD_VOL_ID|MOUNT|DEVICE|NEW_SIZE_GB|SERVICE|AZ|WAVE|LVM"
SERVERS["my-server_data"]="i-0abc123|vol-0abc456|/opt/data|/dev/nvme1n1|50|docker|eu-west-1a|2|0"
```

Field reference:

| Field | Example | Notes |
|---|---|---|
| Instance ID | `i-0abc123` | From AWS console |
| Old volume ID | `vol-0abc456` | Volume to replace |
| Mount point | `/opt/data` | Current mount path |
| Device | `/dev/nvme1n1` | Current device path |
| New size GB | `50` | Target size — use `ceil(used * 1.2)` |
| Service | `docker` | systemd service to stop during swap |
| AZ | `eu-west-1a` | Must match instance AZ |
| Wave | `2` | Processing order (1 = pilot) |
| LVM | `0` | Set to `1` for LVM volumes (will be skipped) |

### 4. Dry run first

```bash
bash ebs_reducer_linux.sh --dry-run --wave 1
```

### 5. Run for real

```bash
# Single server
bash ebs_reducer_linux.sh --server my-server-name

# Specific wave
bash ebs_reducer_linux.sh --wave 1

# All waves (prompts between each)
bash ebs_reducer_linux.sh
```

### Ansible version (AWX/Tower)

```bash
ansible-playbook ansible-linux-ebs.yml \
  -i inventory/hosts \
  -e "ebs_host_limit=10.0.1.25"
```

Set `dry_run: true` in the playbook vars to test without making changes.

---

## What NOT to reduce

| Volume type | Reason |
|---|---|
| Root volumes (`/`) | Requires instance stop + AMI modification — different process entirely |
| Volumes > 80% used | Need expanding, not reducing |
| NFS / EFS mounts | Not real EBS — `df` reports 8.5 exabyte size |
| `/boot`, `/boot/efi` | System partitions, no value in reducing |
| LVM volumes (`/dev/mapper/`) | Cannot be auto-reduced — scripts will skip with instructions |

---

## Wave order (recommended)

| Wave | Scope | Rationale |
|---|---|---|
| Wave 1 | 1–2 pilot servers | Test end-to-end before scaling |
| Wave 2 | Volumes < 50 GB | Low risk, fast |
| Wave 3 | Volumes 50–150 GB | Moderate risk |
| Wave 4 | Volumes 150–500 GB | Longer rsync |
| Wave 5 | Volumes > 500 GB | Schedule in maintenance window |
| Manual | LVM volumes | Cannot be automated |

---

## Estimated downtime (swap phase only)

| Scenario | Downtime |
|---|---|
| Simple app (single service) | 2–5 minutes |
| Docker (few containers) | 3–7 minutes |
| Docker (many containers) | 5–15 minutes |
| Database (MySQL, Mongo) | 5–10 minutes |
| Elasticsearch / OpenSearch | 10–20 minutes |

---

## Known issues

### NFS/EFS mounts appear as 8.5 exabytes
EFS has no fixed size limit and reports `2^63` bytes. Add `nfs` and `nfs4` to your skip list in `LINUX.yml`.

### Volume IDs show as "unknown"
NVMe instances don't correlate device names with AWS API names. Both scripts use `lsblk --serial` to match by EBS volume ID embedded in the NVMe serial number.

### NVMe device not found after attach
The kernel takes a few seconds to enumerate new NVMe devices. Both scripts retry up to 6 times with 10-second waits.

### LVM volumes
Detected via `/dev/mapper/` in the device path. Automatically skipped with printed manual instructions. Use `pvmove` + `vgreduce` or create a new LVM on a fresh volume.

### fstab boot failure
Always run `mount -a` after updating `/etc/fstab`. If it returns no errors, a reboot is safe. If the instance is already in emergency mode, connect via EC2 Serial Console or a rescue AMI to fix the fstab entry.

---

## Rollback

Old volumes are **detached but never deleted** by these scripts. To roll back:

1. Stop the service
2. Unmount the new volume
3. Re-attach the old volume at the original device name
4. Mount it at the original path
5. Restore the original `/etc/fstab` entry
6. Start the service

Delete old volumes only after the service has been running healthy for at least 24–48 hours.

---

## Output

Both scripts write results to:
- A local CSV (`/tmp/ebs_reduce_<job_id>_results.csv`)
- S3 (`s3://<bucket>/linux-reduction-logs/`)

---

## Related post

Full walkthrough with context, wave planning, and Windows instructions:  
[Shrinking AWS EBS Volumes Without Downtime — a complete runbook](https://your-hashnode-username.hashnode.dev/shrinking-aws-ebs-volumes-without-downtime)

---

## License

MIT
