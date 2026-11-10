
# Veeam Backup & Replication

[Veeam Backup & Replication](https://www.veeam.com/products/free/backup-recovery.html) is used as the backup and recovery solution for virtual machines running on Proxmox.

The Community Edition is available free and supports up to 10 workloads.

It is used for:
- Backup: Backing up VMs running on Proxmox.
- Backup Copy: Copying backup data and restore points to a secondary backup repository for redundancy.
- Restore: Recovering virtual machines from backup repositories.

# Configuration

## Integrating Proxmox VE

In the Veeam console, navigate to Inventory -> Virtual Infrastructure, right-click Proxmox VE, and select Add to integrate the Proxmox VE server.

<img width="492" alt="Adding Proxmox VE to Veeam Backup & Replication" src="https://github.com/user-attachments/assets/645a6ed6-eba2-4385-b271-79acccd875fe" />

## Adding a Proxmox VE Backup Worker

A Proxmox VE Worker is a Linux-based VM used to process backup and restore data between Proxmox VE and the backup repositories.

Navigate to Home -> Backup Infrastructure -> Backup Proxies, right-click Backup Proxies, and select Add Proxy. Select Proxmox VE worker, then configure the worker's name, host, storage, network, and IP address. The worker will be created inside Proxmox automatically after these steps.

<img width="303" alt="Adding a Proxmox VE backup worker" src="https://github.com/user-attachments/assets/2ea9369b-7daf-4a50-933c-4871bb7bed18" />

## Creating a Backup Job

Navigate to Home -> Backup Job -> Virtual Machine.

Follow the wizard to configure the backup job:
- Selecting the virtual machines to protect.
- Specifying the backup repository.
- Configuring the backup schedule.
- Defining the backup retention policy.

<img width="302" alt="Creating a virtual machine backup job" src="https://github.com/user-attachments/assets/719a1273-b45d-43db-852b-d27a0f8a3030" />

## Adding a Secondary Backup Repository

A secondary backup repository is configured to provide an additional copy of the backup data.

Navigate to Home -> Backup Infrastructure -> Backup Repositories, right click Backup Repositories, and select Add Repository. Follow the wizard to configure the repository and its storage location.

<img width="293" alt="Adding a secondary backup repository" src="https://github.com/user-attachments/assets/c6d2be0e-6e63-4069-96b3-b1b7b43ff7d6" />

## Creating a Backup Copy Job

A Backup Copy Job is configured to copy backup data from the primary repository to the secondary repository.

Navigate to Home -> Backup Copy -> Image-level backup.

Configure the source backup, target repository, schedule, and retention settings to maintain additional restore points on the secondary storage.

<img width="376" alt="Creating a Backup Copy Job" src="https://github.com/user-attachments/assets/06f0bf97-8c1a-4c3c-8687-9f3d1adb2c34" />

## Restore

A backup is theoretical until you validate it. Remember to test the recovery process before relying on the backups.

To restore a VM, navigate to Home -> Restore, click Proxmox VE. 
<img width="485" alt="image" src="https://github.com/user-attachments/assets/220e4650-c950-48ba-a3b3-3a3f2fe8e55b" />

From the wizard, select:
- Restore from backup
- Entire machine restore
- Entire VM restore
- Select the VM to be restored

# Troubleshooting

Veeam backup service cannot start

