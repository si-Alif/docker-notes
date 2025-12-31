# 🐳 Docker Engine: Behind-the-Scenes Drama

_Or: How Your Container Gets Its Life Together While Everyone Passes the Work Down the Chain_

---

## TL;DR 

let me break this down real quick before we get into the lore.

Imagine Docker Engine as a **toxic workplace hierarchy** where _literally nobody_ wants to do the actual work.

You (the developer) scream "RUN THIS CONTAINER!" at Docker. Docker goes "lol not my problem" and yeets it to **containerd**. containerd looks at it and says "ew, kernel stuff? gross" and delegates to **runc**. And runc? Poor runc is stuck actually talking to Linux and doing the dirty work—creating namespaces, configuring cgroups, and basically giving birth to your container.

**Docker is the CEO** (amazing at meetings, couldn't write a syscall to save its life). **containerd is middle management** (tracks _everything_, touches _nothing_). **runc is the unpaid intern🥀** (does all the work, gets zero credit, exits immediately). **Shims are the babysitters** (watch over the containers after runc dips).

And somehow, this beautiful corporate dysfunction creates the magic we call "containers." 

Now let's get into how this absolute fever dream of software engineering actually works. No cap.

---

## The Origin Story: From "One Big Mess" to "Many Small Messes"

### The "We'll Figure It Out Later" Era 

Back in the ancient times of 2013, Docker was like that friend who says they can do _everything_ themselves and then has a breakdown at 3 AM:

- **The Docker Daemon**: A _chonky_ monolithic binary that contained ALL the code—API, image building, container execution, networking, volumes... basically the whole kitchen sink, the fridge, and somehow also the cat.
- **LXC (Linux Containers)**: Did the actual heavy lifting of talking to the Linux kernel. Think of it as Docker's one friend who actually knew how computers worked.

**Problem #1**: LXC was Linux-only. Docker wanted world domination (cross-platform support), so  they created **libcontainer** to replace LXC. 
	Libcontainer was Docker's own Go library that directly manipulated Linux kernel features.  This was huge because Docker stopped depending on external packages and could now control its own destiny.

_Fun fact: libcontainer eventually became the foundation of runc, which is now maintained by the Open Container Initiative(we'll talk about OCI as well , don't worry)._

**Problem #2**: The monolithic daemon was becoming a maintenance nightmare. Imagine trying to update your car's Bluetooth and accidentally disabling the brakes. Yeah, that kind of energy.

### The Great Architectural Breakup 💔 

Docker looked at its monolithic daemon and said "It's not you, it's your architecture" and proceeded to break up into smaller, specialized tools:

- **containerd**: High-level container lifecycle management
- **runc**: Low-level container execution 
- **shims**: The glue holding this family together
- **BuildKit**: Modern image building

This wasn't just good engineering—it was _survival_. These components are now used by Docker, Kubernetes and basically every container tool that wants to be taken seriously.

---

## The OCI: The Standards Police

Before we go deeper, let's talk about the **Open Container Initiative (OCI)**—the organization that said "Hey, maybe we should have some rules around here before this becomes the Wild West."

The OCI maintains some specifications :

| Specification         | What It Does                       | Current Version | Docker's Primary Implementation |
| --------------------- | ---------------------------------- | --------------- | ------------------------------- |
| **Runtime Spec**      | How to run a container             | **v1.3.0**      | `runc`                          |
| **Image Spec**        | How container images are formatted | **v1.1.1**      | `BuildKit` (and `moby/moby`)    |
| **Distribution Spec** | How to push/pull from registries   | **v1.1.1**      | `distribution` (CNCF project)   |


Think of OCI specs as the **building codes** for containers. You can build your house however you want, but it better have proper plumbing, structural integrity, and not collapse on your neighbors.

> **Note**: Docker Hub is an _implementation_ of a compliant registry following the Distribution Spec—it's not a specification itself!

---

## The Modern Architecture: A Tower of Delegation

Here's the modern Docker Engine architecture visualized:
```mermaid
flowchart TD
    %% Define styles for minimalist aesthetic
    classDef cli fill:#f8fafc,stroke:#4c1d95,stroke-width:2px,rx:6
    classDef daemon fill:#f0f9ff,stroke:#0c4a6e,stroke-width:2px,rx:6
    classDef containerd fill:#f0fdf4,stroke:#166534,stroke-width:2px,rx:6
    classDef shim fill:#fefce8,stroke:#854d0e,stroke-width:2px,rx:6
    classDef runc fill:#fdf2f8,stroke:#9d174d,stroke-width:2px,rx:6
    classDef kernel fill:#f5f3ff,stroke:#5b21b6,stroke-width:2px,rx:6
    classDef protocol fill:#6b7280,color:white,font-size:11px,font-weight:bold,padding:2px 6px,rx:3

    %% Layer 1: Docker CLI
    CLI["<b>Docker CLI</b><br><span style='font-size:12px;color:#64748b'>The friendly receptionist you talk to</span>"]
    
    %% Layer 2: Docker Daemon
    DOCKERD["<b>Docker Daemon</b><br><span style='font-size:12px;color:#64748b'>API server, image management*, networking, volumes</span><br><span style='font-size:11px;color:#94a3b8'>*recently delegated to containerd</span>"]
    
    %% Layer 3: containerd
    CONTAINERD["<b>containerd</b><br><span style='font-size:12px;color:#64748b'>Container lifecycle management daemon</span><br>• Image pulling & storage<br>• Snapshot management<br>• Container state tracking"]
    
    %% Layer 4: containerd-shim-runc-v2
    SHIM["<b>containerd-shim-runc-v2</b><br><span style='font-size:12px;color:#64748b'>The babysitter for each container</span><br>• Keeps STDIN/STDOUT open<br>• Reports container status<br>• Survives daemon restarts"]
    
    %% Layer 5: runc
    RUNC["<b>runc</b><br><span style='font-size:12px;color:#64748b'>Actually creates the container & exits</span>"]
    
    %% Layer 6: Linux Kernel
    KERNEL["<b>Linux Kernel</b><br><span style='font-size:12px;color:#64748b'>Namespaces, cgroups, seccomp, capabilities</span>"]

    %% Protocol nodes with minimal design
    REST_API["REST API"]:::protocol
    GRPC_API["gRPC (CRUD-style API)"]:::protocol
    TTRPC["tTRPC/gRPC via Unix socket"]:::protocol
    EXEC["exec (subprocess)"]:::protocol
    SYSCALLS["syscalls"]:::protocol

    %% Vertical connections with protocol labels
    CLI --> REST_API --> DOCKERD
    DOCKERD --> GRPC_API --> CONTAINERD
    CONTAINERD --> TTRPC --> SHIM
    SHIM --> EXEC --> RUNC
    RUNC --> SYSCALLS --> KERNEL

    %% Apply styles
    class CLI cli
    class DOCKERD daemon
    class CONTAINERD containerd
    class SHIM shim
    class RUNC runc
    class KERNEL kernel

    %% Add spacing and alignment
    style CLI text-align:center
    style DOCKERD text-align:center
    style CONTAINERD text-align:center
    style SHIM text-align:center
    style RUNC text-align:center
    style KERNEL text-align:center
    
    %% Style for better readability
    linkStyle default stroke:#cbd5e1,stroke-width:2px
```


Let's break down each layer, starting from the bottom—because that's where the real work happens and nobody ever gets credit.

---

##  `runc`: The One Actually Doing the Work

### What Even Is runc?

`runc` is the **reference implementation** of the OCI runtime specification. 
 - In human terms: it's the tool that _actually_ gives birth to containers.

When `runc` runs, it talks directly to the Linux kernel and performs the following black magic:

#### 1. Creates Namespaces (Isolation)

Namespaces are how Linux makes a container feel like it's in its own little world. There are **8 types** of namespaces:

|Namespace|What It Isolates|Why It Matters|
|---|---|---|
|**PID**|Process IDs|Container sees itself as PID 1, can't see host processes|
|**NET**|Network stack|Own IP address, interfaces, firewall rules|
|**MNT**|Filesystem mounts|Own view of the filesystem|
|**UTS**|Hostname|Container can have its own hostname|
|**IPC**|Inter-process communication|Isolated shared memory, semaphores|
|**USER**|User/Group IDs|Root in container ≠ root on host|
|**CGROUP**|Control group view|Isolated resource accounting|
|**TIME**|System clocks|Different time perception (added in Linux 5.6)|

_runc sets these up so your container lives in its own Matrix, blissfully unaware of the host system._

#### 2. Configures cgroups (Resource Limits)

**Control groups (cgroups)** are how Linux says "you can only have THIS much CPU and memory, and not a byte more."

**cgroups v1 vs v2:**

|Aspect|cgroups v1 (Legacy)|cgroups v2 (Modern)|
|---|---|---|
|**Hierarchy**|Multiple trees (one per resource type)|Single unified tree|
|**Interface**|Inconsistent file names|Consistent, clean API|
|**Where**|`/sys/fs/cgroup/cpu/`, `/sys/fs/cgroup/memory/`, etc.|`/sys/fs/cgroup/` (single mount)|
|**Delegation**|Complex, error-prone|Secure, explicit semantics|
|**Features**|Basic limits|PSI (Pressure Stall Info), better memory accounting|

Most modern systems use cgroups v2 now.

**Resource controllers include:**

- `cpu.max` — CPU time limits
- `memory.max` — Memory limits (breach = OOM killer visits)
- `io.max` — Disk I/O throttling
- `pids.max` — Maximum number of processes

#### 3. Sets Up Root Filesystem

runc configures the container's root filesystem using the OCI bundle—basically mounting the image layers as the container's `/`.

#### 4. Applies Security Policies

- **Seccomp**: Filters syscalls (blocks dangerous ones)
- **AppArmor/SELinux**: Mandatory access control
- **Capabilities**: Fine-grained privileges (not just root/non-root)

#### 5. Executes the Container Process

Finally, runc calls `exec()` to replace itself with the container's main process.

### The Plot Twist Nobody Talks About 

Here's the thing that confuses everyone: **runc exits immediately after starting the container**.

```text
runc spawns → container starts → runc:  "my work here is done" → runc exits → 💀
```

Wait, so who watches the container? Who keeps STDIN open? Who reports when it crashes?

That's where **shims** enter the chat.

### runc's Resume (Honest Version)

```text
✅ Creates containers (like, actually)
✅ Follows OCI spec perfectly
✅ Blazingly fast (Rust devs in shambles)
✅ Powers literally everything

❌ No image management
❌ No networking magic  
❌ No user-friendly anything
❌ Literally just:  "give me config, I make process, I leave"
❌ Will not text you back
```

Using runc directly is like using assembly language when Python exists. _Technically impressive, practically unhinged._

---

## 🧠 `containerd`: The Middle Manager That Actually Does... Management

### What Is containerd?

If runc is the muscle, **containerd is the nervous system**. It's a long-running daemon (yes, it actually stays alive) that manages the entire container lifecycle:

| Operation    | What containerd Does            |
| ------------ | ------------------------------- |
| **Create**   | Prepares OCI bundle, calls shim |
| **Start**    | Signals shim to start container |
| **Pause**    | Freezes container processes     |
| **Stop**     | Graceful shutdown               |
| **Delete**   | Cleanup container resources     |
| **Monitor**  | Track state, handle events      |
| **Pull**     | Fetch images from registries    |
| **Snapshot** | Manage filesystem layers        |

### The Communication Stack

containerd doesn't just yell at runc directly. The communication flow is:

```mermaid
flowchart TD
    %% Define minimalist styles
    classDef component fill:#ffffff,stroke:#374151,stroke-width:2px,rx:6
    classDef protocol fill:#f5f5f5,stroke:#9ca3af,stroke-width:1.5px,rx:3,padding:3px 8px
    classDef socket fill:#fefce8,stroke:#eab308,stroke-width:1px,rx:3,padding:2px 6px

    %% Compact vertical flow
    A["<b>containerd</b><br><span style='font-size:11px;color:#6b7280'>runtime daemon</span>"]
    
    P1["gRPC/tTRPC"]:::protocol
    
    B["<b>containerd-shim</b><br><span style='font-size:11px;color:#6b7280'>container supervisor</span>"]
    
    P2["exec subprocess<br>CLI invocation"]:::protocol
    
    C["<b>runc</b><br><span style='font-size:11px;color:#6b7280'>OCI runtime</span>"]

    %% Unix socket note (compact)
    S["Unix socket"]:::socket

    %% Vertical connections
    A --> P1 --> B
    B --> P2 --> C
    
    %% Socket connection (minimal)
    P1 -.- S -.-> B

    %% Apply styles
    class A,B,C component

    %% Make arrows more compact
    linkStyle default stroke:#9ca3af,stroke-width:1.5px
    linkStyle 2 stroke:#eab308,stroke-width:1px,stroke-dasharray:3
    linkStyle 3 stroke:#eab308,stroke-width:1px,stroke-dasharray:3
```

**Protocol details:**

- containerd ↔ shim: **tTRPC** (lightweight gRPC variant) over Unix domain sockets
- Shim implements the **TaskService API** (Create, Start, Delete, Exec, Kill, etc.)
- Shim invokes runc as a **subprocess** with OCI config

### What containerd Does NOT Do

Here's the plot twist: **containerd cannot create containers by itself**.

_"But you just said it manages container lifecycle!🙄"_

Yes, but when it's actually time to _create_ one, **containerd**:

1. Converts the Docker image into an **OCI bundle**
2. Forks a **shim** process
3. Tells the shim to invoke **runc**
4. `runc` does the kernel stuff
5. **containerd** washes its hands of the whole affair

It's like a project manager who knows everything about the project timeline but has never written a line of code.

### containerd's Expanding Empire

Originally, containerd was supposed to be simple—just lifecycle management. But then Kubernetes came along and needed:

-  Image pulling (not just Docker daemon's job anymore)
-  Snapshots (for efficient layer management)
-  Content storage
-  Plugins for everything

So containerd grew. But here's the beautiful part: it grew **modularly**. Kubernetes can cherry-pick features:

> "I want image pulling and snapshots, but keep your Docker-style networking opinions away from me."

_Chef's kiss for composable architecture_ 🤌

---

## Shims: The Unsung Heroes (Babysitters)

### Why Do Shims Even Exist?

Remember how runc exits after starting a container? Someone needs to:

- Keep the container process alive
- Report status back to containerd
- Keep STDIN and STDOUT streams open
- Handle container crashes gracefully
- Not die when containerd restarts

Enter the **shim**—specifically `containerd-shim-runc-v2`—a lightweight process that becomes the container's parent after `runc` dips.

### The Shim Architecture

```mermaid
flowchart TD
    %% Ultra-compact styles
    classDef containerd fill:#f8fafc,stroke:#3b82f6,stroke-width:1px,rx:3
    classDef shim fill:#f0f9ff,stroke:#0ea5e9,stroke-width:1px,rx:2
    classDef runc fill:#ecfdf5,stroke:#10b981,stroke-width:0.5px,rx:1
    classDef container fill:#fefce8,stroke:#f59e0b,stroke-width:1px,rx:2

    %% Containerd - compact
    C["containerd<br><span style='font-size:9px;color:#6b7280'>runtime</span>"]:::containerd
    
    %% First chain
    S1["shim-runc-v2"]:::shim
    R1["runc<br><span style='font-size:8px;color:#6b7280'>(exits)</span>"]:::runc
    CT1["PID 12345"]:::container
    
    %% Second chain
    S2["shim-runc-v2"]:::shim
    R2["runc<br><span style='font-size:8px;color:#6b7280'>(exits)</span>"]:::runc
    CT2["PID 12346"]:::container
    
    %% Third chain
    S3["shim-runc-v2"]:::shim
    R3["runc<br><span style='font-size:8px;color:#6b7280'>(exits)</span>"]:::runc
    CT3["PID 12347"]:::container

    %% Vertical connections only
    C --> S1 --> R1 --> CT1
    C --> S2 --> R2 --> CT2
    C --> S3 --> R3 --> CT3

    %% Extra compact styling
    linkStyle default stroke:#9ca3af,stroke-width:0.5px
```



Each container gets its own shim. It's like each container has a personal assistant who never sleeps and never complains.

### Why Shims Are Actually Genius

**1. Daemonless Containers** 

You can restart, update, or even crash the Docker daemon, and your containers keep running. The shims don't care about Docker's drama—they just keep doing their job.

```bash
# This won't kill your containers: 
sudo systemctl restart docker

# Shims:  "And I took that personally?  No, actually I didn't.😼"
```

**2. Efficiency** 

Shims are _tiny_. Like, embarrassingly tiny. They do the absolute minimum work required to keep containers happy—just `stdin`/`stdout` management and status reporting.

**3. Pluggable Runtimes** 

Want to swap `runc` for something spicier? Shims make that possible. This is how:

- **gVisor** (Google's sandboxed runtime using `runsc`)
- **Kata Containers** (VM-based isolation)
- **Firecracker** (AWS's microVM runtime)
- **WasmEdge** (WebAssembly containers)

...all plug into containerd. Same shim interface, different backend. Beautiful.

### Shim Communication Details

```mermaid
flowchart LR
    %% Clean, compact design
    classDef left fill:#e0f2fe,stroke:#0369a1,stroke-width:2px,rx:6
    classDef right fill:#dcfce7,stroke:#16a34a,stroke-width:2px,rx: 6
    classDef center fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,rx:6

    C["<b>containerd</b>"]:::left
    S["<b>shim</b>"]:::right
    
    %% Center connection box
    connection["<div style='text-align:center'>
        <div style='font-weight: 600;color:#059669'>tTRPC Protocol</div>
        <hr style='margin:4px 0;border:0.5px dashed #9ca3af'>
        <div style='font-size:10px;color:#4b5563'>
            <b>Socket:</b> /run/containerd/s/&lt;id&gt;<br>
            <b>API:</b> TaskService
        </div>
    </div>"]:::center
    
    %% Methods in separate node with vertical layout
    methods["<div style='display:grid;grid-template-columns:repeat(2,1fr);gap:3px;font-size:9px'>
        <span style='background:#f3f4f6;padding:2px 4px;border-radius:3px'>Create()</span>
        <span style='background:#f3f4f6;padding:2px 4px;border-radius:3px'>Start()</span>
        <span style='background:#f3f4f6;padding:2px 4px;border-radius:3px'>Delete()</span>
        <span style='background:#f3f4f6;padding:2px 4px;border-radius:3px'>Exec()</span>
        <span style='background:#f3f4f6;padding:2px 4px;border-radius: 3px'>Kill()</span>
        <span style='background:#f3f4f6;padding:2px 4px;border-radius:3px'>Pids()</span>
        <span style='background:#f3f4f6;padding:2px 4px;border-radius: 3px;grid-column:span 2;text-align:center'>State()</span>
    </div>"]

    %% Layout
    C <--> connection <--> S
    connection -- "API Methods" --> methods

    %% Styling
    linkStyle 0,1 stroke:#94a3b8,stroke-width:1.5px
    linkStyle 2 stroke:#94a3b8,stroke-width:1px,stroke-dasharray:3,3
```


---

## The Docker Daemon: The Face of the Operation

### What Does the Daemon Actually Do Now?

After delegating container creation to containerd and container execution to runc, you might wonder: "What's left for the daemon?"

Actually, a lot:

|Component|Responsibility|
|---|---|
|**REST API**|Receives commands from Docker CLI|
|**Image Management**|_Recently delegated to containerd_|
|**BuildKit**|Building images (the `docker build` magic)|
|**Networking**|Bridge networks, overlay networks, DNS|
|**Volumes**|Data persistence and mounting|
|**Swarm**|Orchestration (if you're not using K8s)|
|**The Entire UX**|Making things not terrible to use|

### How a Container Gets Born (The Full Flow)

When you type `docker run nginx`:

```mermaid
flowchart TD
    %% Modern minimalistic style
    classDef user fill:#f0f9ff,stroke:#0ea5e9,stroke-width:2px,color:#0c4a6e
    classDef cli fill:#fef3c7,stroke:#f59e0b,stroke-width:2px,color:#92400e
    classDef daemon fill:#ede9fe,stroke:#8b5cf6,stroke-width:2px,color:#5b21b6
    classDef containerd fill:#fce7f3,stroke:#ec4899,stroke-width:2px,color:#9f1239
    classDef shim fill:#dcfce7,stroke:#10b981,stroke-width:2px,color:#065f46
    classDef runc fill:#fee2e2,stroke:#ef4444,stroke-width:2px,color:#991b1b
    classDef final fill:#e0f2fe,stroke:#06b6d4,stroke-width:2px,color:#164e63
    classDef protocol fill:#f9fafb,stroke:#9ca3af,stroke-width:1px,color:#6b7280,stroke-dasharray:5 5

    START["💻 User Command<br/>"docker run nginx""]:::user
    
    CLI["① Docker CLI<br/>━━━━━━━━━<br/>POST /containers/create<br/>POST /containers/start"]:::cli
    
    SOCKET["🔌 Unix Socket<br/>/var/run/docker.sock"]:::protocol
    
    DAEMON["② Docker Daemon<br/>━━━━━━━━━<br/>Request Handler<br/>Forwards via gRPC"]:::daemon
    
    GRPC["⚡ gRPC Protocol"]:::protocol
    
    CONTAINERD["③ containerd<br/>━━━━━━━━━<br/>• Pull image if needed<br/>• Create snapshots<br/>• Prepare OCI bundle<br/>• Fork shim process"]:::containerd
    
    TTRPC["📡 tTRPC Protocol"]:::protocol
    
    SHIM["④ Shim Process<br/>━━━━━━━━━<br/>containerd-shim-runc-v2<br/>• Receives create request<br/>• Invokes runc<br/>• Becomes parent"]:::shim
    
    RUNC["⑤ runc OCI Runtime<br/>━━━━━━━━━<br/>• Create namespaces<br/>• Configure cgroups<br/>• Setup rootfs<br/>• Apply security<br/>• exec container<br/>• EXIT IMMEDIATELY"]:::runc
    
    FINAL["✅ Container Running<br/>━━━━━━━━━<br/>Shim manages lifecycle<br/>Pipes stay open<br/>Survives daemon restarts<br/><br/>⏱️ Total: 100-500ms"]:::final
    
    %% Flow
    START --> CLI
    CLI --> SOCKET
    SOCKET --> DAEMON
    DAEMON --> GRPC
    GRPC --> CONTAINERD
    CONTAINERD --> TTRPC
    TTRPC --> SHIM
    SHIM --> RUNC
    RUNC --> FINAL
    
    %% Styling
    linkStyle default stroke:#94a3b8,stroke-width:2px
```

All of this happens in milliseconds. Computers are absolutely unhinged, man.

Really great visual of this whole process from the "docker deep dive" book  

![[image-1.png]]

---


## Deep Dive: The OCI Bundle

When containerd tells runc to create a container, it passes an **OCI bundle**—a directory containing:

```text
my-container-bundle/
├── config.json      # Container configuration (the OCI runtime spec)
└── rootfs/          # The container's root filesystem
    ├── bin/
    ├── etc/
    ├── lib/
    ├── usr/
    └── ... 
```

### What's in config.json?

```json
{
  "ociVersion": "1.2.0",
  "process":  {
    "terminal": true,
    "user": { "uid": 0, "gid": 0 },
    "args": ["nginx", "-g", "daemon off;"],
    "env": ["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin"],
    "cwd": "/"
  },
  "root": {
    "path": "rootfs",
    "readonly":  false
  },
  "hostname": "my-container",
  "linux": {
    "namespaces": [
      { "type": "pid" },
      { "type": "network" },
      { "type":  "ipc" },
      { "type": "uts" },
      { "type": "mount" },
      { "type": "cgroup" }
    ],
    "resources": {
      "memory": { "limit": 536870912 },
      "cpu": { "quota": 100000, "period": 100000 }
    }
  }
}
```

This is what runc reads to know how to create your container. It's the recipe. The blueprint. The prophecy.

---

## 🎯 The Mental Model: Lock This In Forever

### The Hierarchy of "Not My Job"

|Layer|Role|Actually Does|Analogy|
|---|---|---|---|
|**OCI Spec**|Defines rules|Nothing (it's a document)|Building codes|
|**runc**|Executes containers|ALL the kernel work, then exits|Construction worker (leaves after building)|
|**shim**|Keeps containers alive|I/O, status reporting, surviving chaos|Babysitter|
|**containerd**|Manages lifecycle|Coordination, images, snapshots|Project manager|
|**Docker Daemon**|User-facing features|API, networking, volumes, UX|CEO|
|**Docker CLI**|Your interface|Converts commands to API calls|Receptionist|

### The Golden Rule

> **Containers basically raise themselves after runc abandons them. Shims are the foster parents. containerd checks in occasionally. Docker takes the credit.**

---

## Bonus: Useful Commands to Flex😼

### Check if you're running cgroups v1 or v2

```bash
stat -fc %T /sys/fs/cgroup/
# Output: cgroup2fs (v2) or tmpfs (v1)
```

### See containerd status

```bash
sudo ctr version
sudo ctr containers list
```

### See what shims are running

```bash
ps aux | grep containerd-shim
```

### Inspect runc directly (for the brave)

```bash
sudo runc list
sudo runc state <container-id>
```

---

## Conclusion: Embrace the Beautiful Chaos

Docker Engine looks complicated because _it is_. But it's complicated for incredibly good reasons:

1. **Modularity** → Each component updates independently (no more monolith nightmares)
2. **Reusability** → containerd and runc power half the internet's infrastructure
3. **Flexibility** → Swap runtimes, upgrade daemons, containers don't care
4. **Standards** → OCI ensures everyone plays nice (mostly)
5. **Resilience** → Daemon crashes don't kill your containers


And remember:

> Docker doesn't run containers. containerd doesn't run containers. runc doesn't even stick around after starting them.
> 
> Containers basically raise themselves. They're built different. 🐳

---

## 📚 References & Further Reading

- [OCI Runtime Specification](https://github.com/opencontainers/runtime-spec)
- [OCI Image Specification](https://github.com/opencontainers/image-spec)
- [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec)
- [containerd Documentation](https://containerd.io/docs/)
- [runc GitHub](https://github.com/opencontainers/runc)
- [Linux Namespaces - Wikipedia](https://en.wikipedia.org/wiki/Linux_namespaces)
- [Kubernetes cgroups v2 Documentation](https://kubernetes.io/docs/concepts/architecture/cgroups/)