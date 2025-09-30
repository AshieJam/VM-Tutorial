# VM Lifecycle on GCP and Azure — Tutorial

## Video
Loom/Zoom: <>

## Prereqs
- Cloud access to GCP and Azure
- No PHI/PII; smallest/free-tier shapes

---

## Google Cloud (GCP)
### Create
1. Console → Compute Engine → Create instance
2. Region/zone: <your choice>
3. Machine type: <smallest available/free-eligible>
4. Image: Ubuntu LTS
5. Boot disk: default minimal
6. Network: default VPC; ephemeral public IP

![GCP create](images/gcp_create.png)

### Start/Stop
- Start: <state shows RUNNING>
- Stop: <state shows TERMINATED/STOPPED>

![GCP running](images/gcp_running.png)

### Delete
- Delete instance and verify no disks/IPs remain


![Azure cleaned](images/gcp_clean.png)

---

## Azure
### Create

Loom: <https://www.loom.com/share/28796cbccb6a4077873c377e4728e041?sid=7788609d-e2b4-4288-b082-8b9018737a12>
![Azure create](images/Azure_create.png)

### Start/Stop
- Start: <state shows RUNNING>
- Stop: <state shows STOPPED>

![Azure running](images/Azure_running.png)

### Terminate
- Terminate and delete boot volume; verify cleanup

![Azure cleaned](images/Azure_clean.png)

---

## Reflections
### Similarities
- <brief bullets>

### Differences
- <brief bullets>

### Preference (Azure vs GCP) and Why
- <one short paragraph>
