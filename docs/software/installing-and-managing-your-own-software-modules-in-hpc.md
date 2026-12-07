---
title: "Installing and Managing Your Own Software Modules in HPC"
description: "Install your own software in a project directory and make it available to your group as an environment module."
icon: lucide/package-plus
tags:
  - Commands
  - Modules
  - Software
  - HPC
---

# Installing and Managing Your Own Software Modules in HPC

!!! danger "No support for custom modules"

    - Computerome does **not** provide support for the custom Environment Modules that users install themselves. We only support tools that we install upon your request.
    - This document is intended solely as a guide to help users install their own tools.
    - We do **not** troubleshoot issues related to custom modules or provide assistance in debugging them.
    - For more information on module file syntax and handling complex module files, refer to the official [Tcl-based Environment Modules documentation](https://modules.readthedocs.io/).

!!! warning "Do not install on the login nodes"

    Any processes running on the login nodes will be automatically terminated. You must **reserve an interactive node** using `iqsub` and install your tool from the reserved node.

!!! info "Requesting software"

    If you would like us to install a tool for you as one of Computerome's managed tools, write to us with the information listed under [Requesting software](module-environment-guide.md#requesting-software).

## Overview

At **Computerome**, we install all environment modules centrally, but we also provide users the opportunity to install and manage their **own software modules** within their designated group space. This guide will walk you through setting up **group-specific software** and making it accessible via **environment modules**.

### Prerequisites

- You **must already have an account** on the HPC system.
- You **must be a member of a group** with write access to `/home/projects/<group_name>/apps/`.
- You should have **basic familiarity with Linux commands**.

## Step-by-Step Guide

### 1. Setting Up Your Software Directory

Your software must be stored in a restricted directory, ensuring **only your group members** have access. Use the following structure:

```bash
mkdir -p /home/projects/<group_name>/apps/<application_name>/<version_name>
```

Example for `softwareX` version `1.2.3`:

```bash
mkdir -p /home/projects/mygroup/apps/softwareX/1.2.3
```

!!! tip "Why this structure?"

    - Keeps different applications separate.
    - Allows multiple versions of the same software to coexist.
    - Makes it easier to manage updates.

### 2. Installing the Software

1. **Reserve an interactive node** using `isrun` before installing the software.
2. **Download** or **copy** the software files to your designated folder:

    ```bash
    cd /home/projects/<group_name>/apps/<application_name>/<version_name>
    ```

3. **Extract and install** the software following its documentation.
4. **Ensure licensing compatibility** (if required).

!!! warning "Host-specific licenses"

    If the software has a host-specific license, you may need to request a **dedicated node reservation** from HPC administrators.

### 3. Creating an Environment Module

To allow your group members to load and use the software **without needing to specify full paths**, create a **module file**.

#### 3.1 Create a Module Directory

```bash
mkdir -p /home/projects/<group_name>/apps/modulefiles/<application_name>
```

#### 3.2 Create a Module File

The module file should be named after the **software version**:

```bash
nano /home/projects/<group_name>/apps/modulefiles/<application_name>/<version_name>
```

```tcl title="softwareX/1.2.3"
#%Module
set root /home/projects/<group_name>/apps/softwareX/1.2.3

prepend-path PATH $root/bin
prepend-path LD_LIBRARY_PATH $root/lib
prepend-path CPATH $root/include
```

### 4. Making Your Modules Available

By default, your custom modules are not visible. Run `module use <path to your module files>` to make them available. Include the following command in your scripts before loading your custom modules:

```bash
module use "/home/projects/<group_name>/apps/modulefiles"
```

### 5. Using the Module

#### 5.1 Verify Module Availability

Run the following command to check if your module is visible:

```bash
module avail
```

If everything is set up correctly, you should see your module listed.

#### 5.2 Load the Software Module

To load your software module, run:

```bash
module load <application_name>/<version_name>
```

Example:

```bash
module load softwareX/1.2.3
```

Once loaded, you can run the software as expected.
