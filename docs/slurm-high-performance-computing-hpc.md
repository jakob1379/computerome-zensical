---
title: "Slurm High-Performance Computing (HPC)"
description: "The Slurm High-Performance Computing (HPC) solution offers access to a secure and powerful storage and compute cluster where data can be analysed and stored. The standard HPC solution is a compute-resource-as-a-service, allowing users to request remote access to dynamic and scalable storage and compute resources as a pay-as-you-go service."
icon: lucide/server
tags:
  - HPC
---

# Slurm High-Performance Computing (HPC)

![Illustration of server racks, a network and a processor](assets/uploads/HPC_01_ced6648d0f.png){ width="200" align=right loading=lazy }

## Introduction

The High-Performance Computing (HPC) solution offers access to a secure and powerful storage and compute cluster where data can be analysed and stored. The standard HPC solution is a compute-resource-as-a-service, allowing users to request remote access to dynamic and scalable storage and compute resources as a pay-as-you-go service.

Users can submit jobs to the cluster’s work queue, and Computerome’s workload and resource management system will ensure that all users share the cluster’s resources evenly and fairly. Users can also reserve resources for a short or longer period in case they need to ensure the resources are available in a specific period and not shared with other users.

To access the HPC solution you need to request an account for you and your users. Once you receive your HPC login you can access the HPC environment and start your research project.

## How To

- :lucide-shield-check: [Setup two factor authentication (2FA)](two-factor-authentication-2fa.md)
- :lucide-log-in: [Log in for the first time](#login)
- :lucide-play: [Run jobs](#running-jobs)
- :lucide-arrow-left-right: [Transfer data](#file-transfer)
- :lucide-folder-kanban: [Administer my project](#project-administration)

## More Information

- [High-Performance Computing (HPC) Solution](https://computerome.dk/hpc-servers)
- [Linux Guides](#useful-guides)
- [Server Status and Maintenance](https://computerome.dk/operational-status)

## Getting Started

This guide will help you start working your research project in [Computerome's High-Performance Computing (HPC)](https://computerome.dk/hpc-servers) environment. Before you can start you will need your login details and to [setup two factor authentication (2FA)](two-factor-authentication-2fa.md). You will receive your login details in a welcome mail once your account is created.

!!! tip "First Time Login"

    To login for the first time you will need:

    1. A Computerome user name
    2. A password
    3. A push token in the privacyIDEA app on your phone

!!! info "Two Factor Authentication (2FA)"

    Computerome uses PrivacyIDEA for two factor authentication (2FA). Please download the PrivacyIDEA app before you login to Computerome. For help, see our [Two Factor Authentication (2FA) guide](two-factor-authentication-2fa.md).

## Login

There are 3 ways to login to Computerome's HPC environment: SSH via terminal, SSH via client, and Open OnDemand. If you need to work with graphical applications we recommend using an SSH client or Open OnDemand, which can display graphical applications. We recommend you download the latest versions of [PuTTY SSH client](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or [MobaXterm SSH client](https://mobaxterm.mobatek.net/download.html).

| Login Service | Operating System | Graphical Applications | Documentation |
| --- | --- | --- | --- |
| SSH via Terminal | Linux, Mac | :fontawesome-solid-circle-check: | [SSH](https://www.openssh.com/manual.html) |
| SSH via Client | Linux, Windows | :fontawesome-solid-circle-check: | [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/docs.html)/[MobaXterm](https://mobaxterm.mobatek.net/documentation.html) |
| Open OnDemand | Linux, Mac, Windows | :fontawesome-solid-circle-check: | [Computerome Open OnDemand](https://ood.computerome.dk/pun/sys/dashboard) |

=== ":lucide-terminal: SSH via Terminal"

    On a Mac or Linux machine open a new Terminal and enter `ssh user_name@hpc.computerome.dk`.Login with the password. Now you will receive an Privacy Identity notification to confirm. After you have confirmed the notification you will be logged into the HPC environment.

    ```console
    $ ssh user_name@hpc.computerome.dk

    # ===============================================================================

    #                      IMPORTANT: TWO-STEP LOGIN NOTICE

    # ===============================================================================

    # ---- AFTER YOU ENTER YOUR PASSWORD, PLEASE APPROVE THE 2FA PUSH ON YOUR PHONE.

    # ---- IF YOU ENTER THE WRONG PASSWORD, YOU WILL STILL GET A 2FA PUSH.
    #      YOU WILL BE ASKED FOR YOUR PASSWORD AGAIN AFTER YOU APPROVE IT.

    # ------------------------------- WRONG OTP VALUE ERROR -------------------------

    # MAKE SURE YOU REFRESH BY PULLING DOWN AND ENTER THE NEW CODE.

    # ------------------- APP IS OPEN WHEN YOU ENTER YOUR PASSWORD ------------------

    # REFRESH THE APP AND ENTER THE NEW CODE OR ACCEPT THE PUSH NOTIFICATION.

    # ---- DOUBLE-CHECK YOUR PASSWORD BEFORE APPROVING THE PUSH NOTIFICATION.

    # ===============================================================================

    Password:
    ```

=== ":lucide-app-window: SSH via Client"

    !!! tip "PuTTY Users"

        PuTTY users need to install an X11 server on their computer before they can work with graphical applications. For help installing an X11 server, see for instance [Xming X Server documentation](http://www.straightrunning.com/XmingNotes/).

    !!! tip "MobaXterm Users"

        Older versions of MobaXterm do not work with 2FA. If you are using an older version of MobaXterm, make the following changes to solve the problem under **Settings > Configuration > SSH**, in **SFTP Settings**:

        - [ ] Enable graphical SSH-browser (must be unchecked)
        - [ ] Automatically switch to SSH-browser tab after login (must be unchecked)
        - [x] Use 2-factor authentication for SSH gateways (must be checked)

=== ":lucide-globe: Open OnDemand"

    The login process is explained in the [Open OnDemand guide](running-jobs/open-on-demand.md).

    !!! tip "VNC Auth Error Message"

        If you get the message "no password configured for VNC Auth", select the following in the ThinLinc Client startup options:

        - [x] End existing session (must be checked)

### Tips and Tricks

!!! tip "SSH Version 2"

    Authorised users are able to login to the HPC environment with SSH Version 2 to the interactive front end node `hpc.computerome.dk`. For security reasons, access is only possible from known internet domains of authorised users.

!!! tip "Broken Pipe Error Message"

    If you are connecting to Computerome through a slightly unstable connection (Internet/WAN/similar), you may experience the "packet_write_wait: ... broken pipe error". You can troubleshoot this by adding `ServerAliveInterval 60` to your `~/.ssh/config` file.

    For PuTTY users: under **PuTTY Configuration > Connection**, set seconds between keepalives to 60.

!!! tip "Gnome GUI on ThinLinc"

    Users may experience that the Gnome GUI runs very slow in ThinLinc. We recommend using other alternatives, such as Mate.

## Useful Guides

Below is a list of useful guides for first time Linux users. If you have suggestions for other guides and learning resources, please [contact us](https://computerome.dk/contact-us) and they will be added to this section. We update this section regularly so Computerome's user community can benefit from new learning resources.

- :fontawesome-solid-file-pdf: [The Linux Command Line by William Shotts](https://altushost-swe.dl.sourceforge.net/project/linuxcommand/TLCL/19.01/TLCL-19.01.pdf)
- :fontawesome-solid-file-pdf: [Introduction to Linux by Machtelt Garrels](https://tldp.org/LDP/intro-linux/intro-linux.pdf)

## Rocky Cheatsheet

!!! info "Manual Pages for Commands"

    Use `man <command>` to learn more about how to use a specific command.

| Bash Variable Commands | Description |
| --- | --- |
| `env` | List current environment variables |
| `echo $NAME` | Output value of `$NAME` variable |
| `export NAME=value` | Set `$NAME` to value in environment |
| `set` | Change value of shell attributes and positional parameters or display list of shell variables and functions |
| `$PATH` | Executable search path |
| `$HOME` | Home directory |
| `$SHELL` | Current shell |

| Partition and Disk Management Commands | Description |
| --- | --- |
| `df` | Report file system disk space usage |
| `mount` | Show what is mounted or mount a file system |
| `umount` | Unmount a file system |
| `fuser` | Identifies processes using files or sockets |
| `lsof` | List open files on the system |

| Directory Operation Commands | Description |
| --- | --- |
| `clear` | Clears your screen |
| `pwd` | Show current directory |
| `cd` | Change directory |
| `ls` | List directory contents |
| `mkdir` | Create new directory |
| `rmdir` | Delete an empty directory |

| File Operation Commands | Description |
| --- | --- |
| `grep` | Search text files for lines containing a matching pattern |
| `locate` | Find files by matching the whole path name |
| `find` | Search for files in a directory hierarchy |
| `cat` | Print a file on the screen, concatenate files |
| `touch` | Create an empty file, change file timestamps |
| `cp` | Copy directories or files |
| `mv` | Moves directories or files |
| `rm` | Removes directories or files (This is how you remove recursively) |
| `ln` | Creates a symbolic or hard link for a file |
| `less` | View a file one page at a time, allows for going backwards |
| `head` | Print the first 10 lines of a file |
| `tail` | Print the last 10 lines of a file |
| `wc` | Count the number of words or characters in a file |
| `stat` | Display file or file system status |
| `cut` | Remove sections from lines of input |
| `paste` | Merge lines of files |

| ls Options | Description |
| --- | --- |
| `-a` | Show all (including hidden) |
| `-R` | Recursive list |
| `-r` | Reverse order |
| `-t` | Sort by last modified |
| `-S` | Sort by file size |
| `-l` | Long listing format |
| `-1` | One file per line |
| `-m` | Comma separated output |
| `-Q` | Quoted output |

| grep Options | Description |
| --- | --- |
| `-i` | Case insensitive search |
| `-r` | Recursive search |
| `-v` | Inverted search |
| `-o` | Show matched part of file only |

## Directory Structure

!!! tip "Best Practices"

    - Project owners are responsible for maintaining their project directory
    - Project owners should inform Computerome when their project is ended
    - Old data should be removed from the project directory once the project is closed
    - When data is no longer in use it should be removed from the `/scratch` directory
    - All project related data should be stored in the project directory

| HPC Project Directory Structure | Recommended Use |
| --- | --- |
| `/home/projects/<project>` | The project home directory which contains the directories below |
| `/home/projects/<project>/apps/modulefiles` | For project specific modulefiles, typically modulefiles for software installed and maintained by the project itself |
| `/home/projects/<project>/archive` | For archived project data |
| `/home/projects/<project>/data` | For project generated data |
| `/home/projects/<project>/people/<user>` | For a project user's private, project related files (e.g. data, scripts etc.) |
| `/home/projects/<project>/scratch` | For temporary data |

!!! info "Note"

    You should go directly to `/home/projects/<project>` (e.g. `cd /home/projects/<project>`) to access it.

    Often, it will not be visible if you just list (e.g. `ls /home/projects` or `ls /home/projects/<project>/data`).

## User Home Directory

All HPC users have a home directory `/home/people/<user>` which contains their environment setup and other user specific information. The `/home/people/<user>` directory is limited to 10GB and free of charge. For security reasons, only you can access your own home directory. Because users often switch projects, graduate, or change employment, project related data (e.g. results, project modulefiles) should never be stored in the `/home/people/<user>` directory. All project related data must be stored in your HPC project directory.

## File Transfer

To securely and safely transfer data to Computerome, we recommend using the following file transfer services: scp, rsync, SFTP commands or SFTP clients like FileZilla or Cyberduck. However, in order to use these, you need to connect to **transfer.computerome.dk**.

!!! info "Note"

    You cannot login via ssh to transfer.computerome.dk, it **only** supports file transfer protocols, e.g. sftp, rsync.

Any rsync and SFTP transfers running on the login node (ssh.computerome.dk), will be terminated at the discretion of the system administrators, in order to avoid server overload.

| File Transfer Service | Operating System | 2FA | Documentation |
| --- | --- | --- | --- |
| [File Manager](https://files.computerome.dk/index.php/login) | Linux, Mac, Windows | Google Authenticator/PrivacyIDEA Identity | [File Manager Documentation](#file-manager) |
| [FileZilla](https://filezilla-project.org/) | Linux, Mac, Windows | PrivacyIDEA Identity | [FileZilla Wiki](https://wiki.filezilla-project.org/Main_Page) |
| [Cyberduck](https://cyberduck.io/) | Mac, Windows | PrivacyIDEA Identity | [Cyberduck Wiki](https://docs.cyberduck.io/) |
| [WinSCP](https://winscp.net/eng/index.php) | Windows | PrivacyIDEA Identity | [WinSCP Documentation](https://winscp.net/eng/docs/start) |

!!! info "Note"

    You should configure your file transfer service to go directly to `/home/projects/<project>`.

### File Manager

!!! info "Request Access to File Manager"

    To use [File Manager](https://files.computerome.dk/index.php/login) please contact the Computerome support team to request access. Either use the [Contact us](https://computerome.dk/contact-us) form or write to [computerome@dtu.dk](mailto:computerome@dtu.dk).

Before you can use [File Manager](https://files.computerome.dk/index.php/login) you need to download the Google Authenticator app for either [iOS](https://apps.apple.com/us/app/google-authenticator/id388497605?platform=iphone) or [Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=da&gl=US). We recommend using the [Mozilla Firefox](https://www.mozilla.org/en-US/firefox/new/) browser with [File Manager](https://files.computerome.dk/index.php/login) for the best experience.

- :fontawesome-solid-video: [How to login](https://delphiapp.computerome.dk/strapi/uploads/data_and_storage_file_manager_loggingin_979795cb1e.mp4)
- :fontawesome-solid-video: [How to add directories](https://delphiapp.computerome.dk/strapi/uploads/data_and_storage_file_manager_adding_directories_7451c75cc0.mp4)
- :fontawesome-solid-video: [How to share files](https://delphiapp.computerome.dk/strapi/uploads/data_and_storage_file_manager_sharing_files_abf74ace8e.mp4)
- :fontawesome-solid-video: [How to upload files](https://delphiapp.computerome.dk/strapi/uploads/data_and_storage_file_manager_uploading_files_b2e2dfd3e7.mp4)
- :fontawesome-solid-video: [How to search files](https://delphiapp.computerome.dk/strapi/uploads/data_and_storage_file_manager_searching_files_b6182ba6ce.mp4)

### FileZilla

In order to use [FileZilla](https://filezilla-project.org/) it needs to be configured to work with Computerome's two factor authentication (2FA) service, PrivacyIDEA.

!!! tip "FileZilla Configuration"

    Global:

    - Go to **Edit > Settings > Transfers**
    - Change **Maximum simultaneous transfers** to 1

    Site Profile/Bookmark:

    - Go to **File > Site Manager > (your profile) > Transfer Settings**
    - Check **Limit number of simultaneous connections**
    - Change **Maximum number of connections** to 1
    - Change **Login type** to Interactive

!!! info "Quickconnect"

    Please be aware that Quickconnect no longer works with 2FA in recent versions of [FileZilla](https://filezilla-project.org/).

### Cyberduck

In order to use [Cyberduck](https://cyberduck.io/) it needs to be configured to work with Computerome's two factor authentication (2FA) service, PrivacyIDEA Identity.

!!! tip "Cyberduck Configuration"

    Global:

    - Go to **Edit > Preferences > Transfers**
    - Change **Transfer Files** to Use Browser Connection

    Site Profile/Bookmark:

    - Right click your Profile and select **Edit Bookmark**
    - Change **Transfer Files** to Use browser connection

## Data Backup and Storage

Computerome does not offer a long-term archive solution or cold storage services for project data. We are working on providing a data archiving solution in the future.

## Snapshot Recovery

All NFS files and directories are protected by an automated **snapshot mechanism**, which allows you to restore files to previous versions. Snapshots are taken at different intervals and retained for varying durations:

- **Hourly snapshots**: retained for the past **12 hours**
- **Daily snapshots**: retained for the past **7 days**
- **Weekly snapshots**: retained for the past **4 weeks**

**Snapshot Retention**

This means you always have:

- Hourly versions of your files (up to 12 hours back)
- Daily versions of your files (up to 7 days back)
- Weekly versions of your files (up to 4 weeks back)

**How to Restore Files**

1. Navigate to the directory where the file last existed:

    ```console
    $ cd /home/projects/<project-name>/<path-to-directory>
    ```

2. List the available snapshots:

    ```console
    $ ls .snapshots
    @GMT-2025.09.06-21.02.22
    @GMT-2025.09.06-22.02.22
    ...
    ```

    Each entry corresponds to the date and time the snapshot was taken.

    - Example: `@GMT-2025.09.06-21.02.22` → snapshot from 21:02 on September 6, 2025.

3. Change into the snapshot directory:

    ```console
    $ cd .snapshots/@GMT-2025.09.06-21.02.22
    ```

4. Locate the file you want to restore, then copy it back to your working directory:

    ```console
    $ cp myfile.txt /home/projects/<project-name>/<target-directory>/
    ```

More information at [HPC Storage Wiki](storage/hpc-storage.md)

## Running Jobs

Users access the Computerome HPC cluster through the login node:

```text
hpc.computerome.dk
```

Example:

```console
$ ssh username@hpc.computerome.dk
```

Users interact with SLURM by submitting jobs that request computing resources.

A SLURM job requests:

- CPU resources
- Memory
- Runtime
- GPU resources (if required)
- Partition
- Account (Mandatory for any job to be submitted)

### Basic SLURM Workflow

The typical workflow is:

```mermaid
flowchart LR
    A[Create job script] --> B[Submit job]
    B --> C[Monitor job]
    C --> D[Retrieve results]
```

### Available Partitions

The cluster provides several partitions based on Node types as mentioned before in [node types](compute/hpc-compute.md#node-types).

| Partition | Purpose |
| --- | --- |
| `thinnode` | General CPU workloads |
| `noib` | CPU nodes without InfiniBand |
| `fatnode` | High-memory workloads |
| `gpuv1` | NVIDIA V100 GPU jobs |
| `gpua1` | NVIDIA A100 GPU jobs |

### Required Job Parameters

All jobs must specify:

```bash
#SBATCH --account=<account>
#SBATCH --job-name=<name>
#SBATCH --time=<time>
#SBATCH --ntasks=<tasks>
#SBATCH --mem=<memory>
```

Example:

```bash
#SBATCH --account=my_project
#SBATCH --job-name=test
#SBATCH --time=01:00:00
#SBATCH --ntasks=4
#SBATCH --mem=8G
```

### Common Commands

| Task | Command |
| --- | --- |
| Check available nodes | `sinfo` |
| Submit a job | `sbatch job.sh` |
| View jobs | `squeue` |
| Cancel a job | `scancel JOB_ID` |
| View job details | `scontrol show job JOB_ID` |

### Storage

Temporary job storage is available through:

```text
/scratch/$USER/$SLURM_JOB_ID
```

Example:

```bash
cd /scratch/$USER/$SLURM_JOB_ID
```

Scratch data is automatically removed after the job finishes.

Permanent results should be copied to `$HOME` or project storage.

!!! tip "Memory Allocation"

    Please note that the node OS uses a small portion of memory. Therefore, the maximum memory that can be allocated to a job for **thin nodes and GPU nodes type 1 is 180 GB**, **for GPU nodes type 2 is 390 GB** and for **fat nodes it is 1500 GB**.

### Best Practices

Please follow the queueing system best practices to ensure all users can benefit from a stable and well-functioning system.

- Never run jobs or scripts on the login nodes
- Use the `sbatch` command to submit batch jobs
- Add a delay between jobs when submitting multiple jobs
- Use job arrays for submitting multiple identical jobs
- Use `isrun` for testing and interactive jobs
- Use software modules in your pipelines for better environment control
- Always included your "account" parameter when submitting jobs
- Scripts submitted to the queuing system should mainly consist of queueing system parameters and job executions
- Always specify which type of partition you require in order to avoid unwanted costs, if you do not request a specific node type, your job may be submitted to a GPU node

!!! warning "Login Node"

    Do not run anything compute related on Computerome HPC login nodes (through `hpc.computerome.dk`).

    These nodes are only provided for access to Computerome, and should not be used as a personal workstation or for any sort of general work, including data management.

    In principle, the only things you should have there are:

    - Your login session
    - [OPTIONAL] A terminal multiplexer (TMUX, SCREEN, or similar)
    - Queueing system job submission(s), either regular or interactive job(s)

    Any compute activities, running on the login nodes, will be terminated at the discretion of the system administrators, in order to avoid server overload.

### Job Submission and Project Membership

In order to give a user access to data generated in a project, jobs must be submitted with parameters `---account==<group_name>`. Users who are members of `<group_name>` will then be able to access the generated data in the project's directory. `--account` supplies account information for use in the SLURM Accounting Manager.

To check your group membership use the `id` command. In most cases it will follow the format `xx_12345`.

```console
$ id

uid=00001(user) gid=00001(user)
groups=00001(user),2345(xx_12345),4321(xx_54321)
```

Look for the group(s) that do not match the user uid/gid. Then locate those groups in the `/home/projects/` directories:

```console
$ ls -l /home/project | grep -e xx_12345 -e xx_54321

drwxr-x--- 8 user xx_12345 147 Jan 19 12:45 xx_12345
drwxr-x--- 4 user xx_54321 48 Sep 26 12:27 xx_54321
```

### Script File Example

#### SLURM Job Submission

The `$SLURM_...` environment variables are automatically set by SLURM when a job is submitted and executed on a compute node.

If you have already loaded some modules in your login environment, you may not need to specify them again in your job script. However, we recommend explicitly loading all required modules in the job script, as this improves portability and serves as a reminder of the software requirements.

We also strongly advise against exporting your entire login environment using the `--export=ALL` option when submitting jobs, as this can make it harder to debug potential errors during runtime and may introduce unexpected environment dependencies.

The complete list of SLURM environment variables is documented in the official [SLURM documentation – Environment Variables](https://slurm.schedmd.com/sbatch.html#SECTION_INPUT-ENVIRONMENT-VARIABLES).

Further examples of SLURM job submission are available in the [SLURM sbatch documentation](https://slurm.schedmd.com/sbatch.html).

See below for an example script to be submitted using `sbatch`:

```bash title="Example job script"
#!/bin/bash

### Note: No commands may be executed before the #SBATCH directives.
### All #SBATCH directives must appear before the first executable command.

### Account information
#SBATCH --account=pr_12345

### Job name (comment out the next line to use the script filename as the job name)
#SBATCH --job-name=test

### Output files (comment out the next two lines to use the default job output filename)
#SBATCH --error=test.err
#SBATCH --output=test.log

### Only send mail when job is aborted or terminates abnormally
### Uncomment and configure your email address if required
##SBATCH --mail-type=FAIL
##SBATCH --mail-user=your-email@example.com

### Number of nodes and processors per node
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH --cpus-per-task=1

### Memory
#SBATCH --mem=120G

### Requesting time - format is HH:MM:SS (here, 12 hours)
#SBATCH --time=12:00:00

# Go to the directory from where the job was submitted
# The default submission directory is the current working directory.

echo "Working directory is $SLURM_SUBMIT_DIR"
cd "$SLURM_SUBMIT_DIR"

### Here follows the user commands:

# Define number of allocated processors
NPROCS=$SLURM_NTASKS

echo "This job has allocated $NPROCS processors"

# Load all required modules for the job
module load tools
module load perl/5.20.2
module load <other stuff>

# This is where the work is done
# Make sure that this script is not bigger than 64 KB (~150 lines).
# Otherwise, put the commands in a separate script and execute it from here.

<your script>
```

### Submitting and Managing Jobs

| Task | Command |
| --- | --- |
| Submit a job | `sbatch job.slurm` |
| Check the status of your jobs | `squeue -u $USER` |
| Cancel a submitted job | `scancel JOBID` |
| Check information about a completed job | `sacct -j JOBID` |

### Job Arrays

Here is the detailed documentation for [Array Jobs](running-jobs/slurm-array-jobs.md)

### Interactive Jobs

It is strongly recommended to work interactively when you want to test submission scripts. To start an interactive session use the `isrun` command. After you have answered the questions below you will be redirected to your own private node which you will be able to use for testing without affecting other users.

```console
$ isrun

[ Interactive job ]

  => [ Select account ]

    => [ Select time needed (non extendable) ]

      => [ Enter number of Processors needed (1-40) ]

       => [ Select partition thinnode, fatnode, gpuv1, gpua1 ]

         => [ Enter number of GPUs needed (0-1) ]

            => [ Enter amount of memory needed ]
```

### Tips and Tricks

#### Running jobs under different projects

If you need to run jobs under different projects, for instance *pr_12345* and *pr_54321*, you must make sure that each project gets accounted for separately in the system's accounting statistics. You need specify the relevant project account (for example, *pr_54321*) for each individual job by using these flags to the `sbatch` command:

```bash
sbatch --account=pr_54321 ...
```

Or in the job script file, add line like this near the top:

```bash
#SBATCH --account=pr_5432
```

#### Estimating job resource requirements

The first time you run your script, you may not have a clear picture of what kind of resource requirements it has. To get a rough estimate, you could submit a job to a full node, with a large walltime.

Thin node:

```bash
sbatch --account=<group_NAME> --partition=thinnode --nodes=1 --ntasks=40 --mem=180G --time=99:00:00 --mail-type=NONE <script>
```

Fat node:

```bash
sbatch --account=<group_NAME> --partition=fatnode --nodes=1 --ntasks=40 --mem=1200G --time=99:00:00 --mail-type=NONE <script
```

To see the actual resource usage, use the output from the `sacct` command. Add `sacct -j "$SLURM_JOB_ID" --format=JobID,JobName,State,Elapsed,TotalCPU,AllocCPUS,ReqMem,MaxRSS,MaxVMSize` to the bottom of your script, which will generate output similar to the following:

```text
JobID          JobName      State       Elapsed    TotalCPU   AllocCPUS  ReqMem  MaxRSS     MaxVMSize
------------   ----------   ----------  ---------  --------  ---------  ------  ---------  ---------
123456         test         COMPLETED   12:00:35   323:00:30  28         120G    1129928K   3082824K
123456.batch   batch        COMPLETED   12:00:35   323:00:30  28
123456.extern  extern       COMPLETED   12:00:35   00:00:00   28
```

The `TotalCPU` field shows the total CPU time used by the job, `MaxRSS` shows the maximum resident memory used, and `Elapsed` shows the total wall-clock time. The `ReqMem` field shows the memory requested when submitting the job.

Note that accounting information from `sacct` is generally available after the job has finished. To monitor resource usage while the job is running, use the `sstat` command instead:

```bash
sstat -j "$SLURM_JOB_ID" --format=JobID,AveCPU,MaxRSS,MaxVMSize
```

#### Requesting minimum memory size

!!! info "Maximum physical amount of RAM"

    Do not request the maximum physical amount of RAM, since the RAM memory available to users is slightly less than the physical RAM memory.

A number of node features can be requested. For example, you may require a minimum physical memory size by requesting:

```bash
sbatch --account=<group_NAME> --partition=thinnode --nodes=2 --ntasks=80 --mem=180G --time=99:00:00 --mail-type=NONE <script>
```

i.e.: 2 entire nodes, 16 CPU cores on each, the total memory of all nodes >= 120 GB RAM.

### Running parallel jobs using MPI

```bash title="Example MPI job script"
#!/bin/bash

# General MPI job on Computerome
# Intel MPI + InfiniBand across multiple nodes

# Submit:
# sbatch mpi_job.sh

# Change node count:
# sbatch --nodes=4 mpi_job.sh

# Total MPI ranks = nodes x tasks-per-node

#SBATCH --partition=thinnode
#SBATCH --job-name=MPI_JOB
#SBATCH --output=MPI_JOB_%j.out
#SBATCH --error=MPI_JOB_%j.err
#SBATCH --account=sysadmin
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL

# --------------------------------------------------
# 1. Resource allocation
# --------------------------------------------------

#SBATCH --nodes=3
#SBATCH --ntasks-per-node=40
#SBATCH --cpus-per-task=1
#SBATCH --mem=20G

set -euo pipefail

# --------------------------------------------------
# 2. Application configuration
# --------------------------------------------------

# Working directory
WORK_DIR="${SLURM_SUBMIT_DIR:-$PWD}"

# MPI application
APP="./my_mpi_program"

# Application arguments
APP_ARGS=""

cd "$WORK_DIR" || {
    echo "ERROR: Working directory not found: $WORK_DIR"
    exit 1
}

if [[ ! -x "$APP" ]]; then
    echo "ERROR: MPI executable not found or not executable: $APP"
    exit 1
fi

# --------------------------------------------------
# 3. Load modules
# --------------------------------------------------

module use /services/tools/modulefiles

module load tools
module load computerome_utils/2.0

# Load the Intel MPI module available on Computerome.
# Replace with the appropriate module for your application.
# Example:
# module load intelmpi/<version>

echo "Loaded modules:"
module list

# --------------------------------------------------
# 4. Calculate MPI resources
# --------------------------------------------------

NP="${SLURM_NTASKS}"
PPN="${SLURM_NTASKS_PER_NODE%%(*}"

echo "MPI processes per node: $PPN"
echo "Total MPI processes: $NP"

# --------------------------------------------------
# 5. Configure MPI environment
# --------------------------------------------------

# Avoid conflicting Slurm TRES settings
unset SLURM_TRES_PER_TASK

# Allow memory locking for InfiniBand
ulimit -l unlimited

# Remove inherited Open MPI / UCX settings
unset OMPI_MCA_btl
unset OMPI_MCA_pml
unset UCX_TLS
unset UCX_NET_DEVICES

# Intel MPI fabric configuration
export I_MPI_FABRICS=shm:ofi

# Libfabric provider
export FI_PROVIDER=mlx

# InfiniBand configuration
# Only configure these if supported by your provider.
# export FI_VERBS_IFACE=ib0
# export FI_VERBS_DEVICE_NAME=mlx5_0

# Intel MPI debugging
export I_MPI_DEBUG=5

# --------------------------------------------------
# 6. Print job information
# --------------------------------------------------

echo "------------------------------------------"
echo "Job ID:       $SLURM_JOB_ID"
echo "Job name:     $SLURM_JOB_NAME"
echo "Nodes:        $SLURM_JOB_NODELIST"
echo "Node count:   $SLURM_JOB_NUM_NODES"
echo "Ranks/node:   $PPN"
echo "Total ranks:  $NP"
echo "Application:  $APP"
echo "Working dir:  $PWD"
echo "Start time:   $(date)"
echo "------------------------------------------"

# --------------------------------------------------
# 7. Run MPI application
# --------------------------------------------------

echo "Starting MPI application..."

set +e

mpiexec -n "$NP" -ppn "$PPN" $APP $APP_ARGS

EXIT_CODE=$?

set -e

# --------------------------------------------------
# 8. Job summary
# --------------------------------------------------

echo "------------------------------------------"
echo "MPI exit code: $EXIT_CODE"
echo "End time:      $(date)"
echo "------------------------------------------"

exit "$EXIT_CODE"
```

## Project Administration

!!! info "Project Administration"

    Request access and administer your project in Computerome's HPC environment using the following forms. Please download and fill in the relevant form and send it to [computerome@dtu.dk](mailto:computerome@dtu.dk). For more information, see our [Terms of Use](https://computerome.dk/terms-of-use) and follow this [page](managing-projects/hpc-projects.md)
