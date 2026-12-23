---
title: "Internet Mechanics: Publishing Flat Text Files for Free"
aliases:
  - Internet Mechanics
  - From URL to Published Text Files
tags:
  - internet
  - static-sites
  - web-hosting
  - github-pages
  - publishing
  - learning-module
---

# Learning Module: From “How Does the Internet Work?” to Publishing Your Flat Text Files for Free

> [!abstract] The whole module in one sentence
> Your collection of plain `.txt` or `.md` files ==is already a static site==. To publish it for free, you only need to put those files where a hosting provider’s HTTP server can find them—the provider quietly handles DNS, TCP/IP, and HTTPS for you.

**Who this is for:** someone with a collection of plain `.txt` or `.md` documents who wants to make them available through a public network, ==without paying anything and without understanding server administration==. The module starts with the mechanics of how a web request actually travels, then narrows down to the simplest free publishing path available today.

## Module Map

The module has **four core parts plus a review section**:

1. **[[#Part 1: The Mechanics — What Happens When Someone Visits Your Content|Part 1 — The mechanics]]**: what happens when someone visits a URL.
2. **[[#Part 2: What a Static Site Really Is|Part 2 — What a static site really is]]**: why your content does not need a server.
3. **[[#Part 3: The Free Hosting Landscape|Part 3 — The free hosting landscape]]**: the main zero-cost options and their trade-offs.
4. **[[#Part 4: The Simplest Free Path — GitHub Pages Step by Step|Part 4 — The simplest free path]]**: a step-by-step route you can follow with your flat text files.
5. **[[#Part 5: Key Takeaways and Common Pitfalls|Part 5 — Review]]**: takeaways, pitfalls, a plain-language glossary, and a self-check.

```mermaid
mindmap
  root((Internet Mechanics))
    1 Mechanics
      DNS turns a name into an IP address
      TCP and IP move packets reliably
      HTTP is the request and response
    2 Static sites
      Files delivered exactly as stored
      No server code or database
      Files, entry point, and host
    3 Free hosting
      GitHub Pages for lasting text
      Cloudflare Pages for unlimited bandwidth
      Netlify and Vercel for app features
      BrewPage for instant sharing
    4 Publish on GitHub Pages
      Prepare files
      Create a public repository
      Upload
      Enable Pages
      Verify and share
    5 Review
      Takeaways
      Pitfalls
      Glossary
      Self-check
```

> [!tip] How to use this module
> Read the prose once, then use the diagrams and callouts as your revision sheet. Most Mermaid diagrams render automatically in Obsidian’s reading view and live preview.

---

## Part 1: The Mechanics — What Happens When Someone Visits Your Content

> [!abstract] Part 1 in one line
> A visit is a relay: **DNS** finds the server, **TCP/IP** carries the packets reliably, and **HTTP** asks for the file and brings the bytes back.

When you make your files available at a public URL, you are relying on a chain of protocols. You do not need to configure them yourself, but understanding the chain will make every hosting decision clearer.

```mermaid
flowchart TB
    subgraph APP["Application layer — what you use"]
        HTTP["HTTP or HTTPS<br/>Ask for a path, get a file back"]
    end
    subgraph TRANS["Transport layer — reliability"]
        TCP["TCP<br/>Splits data, checks it, resends losses, restores order"]
    end
    subgraph NET["Internet layer — delivery"]
        IP["IP<br/>Labels every packet and routes it toward the destination"]
    end
    HTTP --> TCP --> IP
```

### 1.1 DNS: Turning a Name into an Address

Every device on the public internet has an **IP address**, a number that identifies where it can be reached. **DNS** (the Domain Name System) is the internet’s phone book: it translates a human-readable name like `example.com` into the IP address of the machine that will answer the request.

The resolution happens in stages. Your computer asks a local **recursive resolver** (usually operated by your ISP or a public resolver). That resolver may already have the answer cached from a previous lookup; if not, it walks the DNS hierarchy—root servers, then the top-level domain (`.com`, `.org`, etc.), then the authoritative nameserver for the specific domain—until it learns the IP address. The result is then cached for a period so future lookups are fast.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant R as Recursive resolver
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as Authoritative nameserver
    B->>R: What is the IP for example.com?
    alt Answer is cached
        R-->>B: Return the cached IP address
    else Not cached — walk the hierarchy
        R->>Root: Who handles .com?
        Root-->>R: Ask the .com TLD server
        R->>TLD: Who knows example.com?
        TLD-->>R: Ask its authoritative nameserver
        R->>Auth: What is example.com's IP?
        Auth-->>R: The IP address
        R->>R: Cache the answer for next time
        R-->>B: Return the IP address
    end
```

> [!tip] Practical takeaway for publishing
> When you publish through a hosting provider, the provider gives you a hostname (for example, `yourname.github.io`), and the provider’s DNS infrastructure makes that hostname resolve to servers that can deliver your files. ==You do not have to run DNS yourself== unless you choose to attach a custom domain later.

### 1.2 TCP and IP: Moving Packets Reliably

Once the browser knows the IP address, it needs to exchange data with the server. The internet is a **packet-switched** network: data is broken into small packets, and each packet is labeled with sender and receiver information using IP. Routers pass packets along without needing to understand the whole conversation; their job is to move individual packets toward the destination.

```mermaid
flowchart LR
    F["A file to send<br/>for example chapter1.txt"] --> IP["IP breaks the file<br/>into small packets"]
    IP --> P1["Packet 1"]
    IP --> P2["Packet 2"]
    IP --> P3["Packet 3"]
    P1 --> R1["Router"]
    P2 --> R2["Router"]
    P3 --> R3["Router"]
    R1 --> AR["Packets arrive<br/>possibly out of order"]
    R2 --> AR
    R3 --> AR
    AR --> TCP["TCP reassembles them in order<br/>and resends anything lost"]
    TCP --> B["The browser sees one clean,<br/>intact stream of data"]
```

Because individual packet delivery can be unreliable, the **Transmission Control Protocol (TCP)** sits above IP and provides reliability. TCP establishes a connection, breaks the data into segments, checks for errors, and retransmits anything that is lost. Only after the packets are reassembled in order does the application layer see a clean stream of data. This is why your browser can request a file and receive it intact even though the underlying network is not perfect.

> [!note] What TCP adds on top of IP
> - Establishes a connection
> - Breaks the data into segments
> - Checks for errors
> - Retransmits anything that is lost
> - Reassembles packets in order before the application sees them

### 1.3 HTTP: The Request–Response Conversation

The application-layer protocol that browsers and web servers use is **HTTP** (or **HTTPS** when encrypted). The pattern is a simple request–response exchange:

- The **client** (your browser) sends a **request** for a specific resource, such as `/notes/chapter1.txt`.
- The **server** processes the request and sends back a **response** containing a status code and, if the request succeeded, the content of the file.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant S as Static hosting server
    B->>S: GET /notes/chapter1.txt
    Note right of S: Find the uploaded file at that path
    S-->>B: 200 OK, followed by the file's bytes
    Note over B,S: No application code runs per visitor
```

| Part of the exchange | What it does |
|---|---|
| **Request** | Names the resource the browser wants, such as `GET /notes/chapter1.txt` |
| **Status code** | Says whether it worked—for example `200 OK`, or `404 Not Found` if the path does not exist |
| **Body** | Carries the file content when the request succeeds |

A static hosting service is, in essence, a highly optimized HTTP server that does one thing extremely well: given a request for a path that corresponds to a file you uploaded, it sends that file back. There is ==no application code running on the server to generate a different response for each visitor==. That is the entire reason static hosting can be offered for free at enormous scale.

### 1.4 Putting It Together: One Visit in Five Steps

```mermaid
timeline
    title One visit in five steps
    section Ask
        URL entered : Browser extracts the hostname
    section Resolve
        DNS lookup : Hostname becomes the host server's IP address
    section Connect
        TCP connection : Plus a TLS handshake for HTTPS encryption
    section Request
        HTTP request : Browser asks for notes/chapter1.txt
    section Respond
        HTTP response : Host returns the file's bytes and the browser displays them
```

1. You (or someone else) type or click a URL: `https://your-site.example/notes/chapter1.txt`.
2. The browser extracts the hostname and uses **DNS** to get the IP address of the hosting provider’s server.
3. The browser opens a **TCP** connection to that server (and, for HTTPS, performs a **TLS handshake** to encrypt the connection).
4. The browser sends an **HTTP request** for `/notes/chapter1.txt`.
5. The hosting server finds the file corresponding to that path and sends an **HTTP response** containing the file’s bytes. The browser displays or downloads it.

> [!important] Your only publishing job
> Place your files where a hosting provider’s HTTP server can find them ==at the paths you want to expose==.

---

## Part 2: What a Static Site Really Is

> [!abstract] Part 2 in one line
> A static site is ==just files delivered exactly as stored==—no server-side program, no database, no application logic running per visitor.

A **static site** is a collection of files that are delivered to visitors exactly as they are stored. There is no server-side program generating pages on the fly, no database query, and no application logic running on the server.

> [!quote] Why static hosting can be free
> “Your app is just files: `index.html`, `styles.css`, `app.js`… Deploying means copying them to a server that hands them to anyone who visits a URL. There is no server code to run, no database to set up. That is why it can be free.”

| Question | Static site (yours) | Server-generated app |
|---|---|---|
| What does the server send? | Files exactly as stored | Pages built on the fly |
| Server-side code per visit? | None | Yes |
| Database? | None | Often |
| Framework or build step needed? | No | Usually |
| Cost at scale? | Very cheap—free tiers are viable | Needs compute and database resources |

This matters for your use case because a collection of flat text documents is ==already a static site in the purest sense==. You do not need a framework, a build step, or a database. You need three things:

```mermaid
flowchart LR
    subgraph YOU["Already in your hands"]
        F["📁 Files<br/>Text documents whose folders<br/>mirror the URLs you want"]
        E["🏠 Entry point<br/>index.html at the root<br/>optional but visitor-friendly"]
    end
    subgraph NEED["The only missing piece"]
        H["🌐 Free hosting provider<br/>Serves the files over HTTP(S)"]
    end
    F --> H
    E --> H
    H --> V["👀 Visitors<br/>at your public URL"]
```

1. **Files**: your text documents, in a folder structure that reflects the URLs you want.
2. **An entry point**: for a website, that is usually an `index.html` file at the root. For a raw collection of text files, an index page is optional but helpful; visitors can also navigate directly to individual file paths if they know them.
3. **A hosting provider** that will serve those files over HTTP(S) for free.

> [!note] The hosting provider is the only piece not already in your hands
> The rest of this module focuses on choosing one and using it.

---

## Part 3: The Free Hosting Landscape

> [!abstract] Part 3 in one line
> Free tiers differ mainly in **permanence, limits, and setup effort**. For a lasting text collection, ==GitHub Pages is the simplest default==.

Several providers offer free static hosting. The differences that matter for a collection of text documents are: whether the free tier is permanently free or credit-based, whether there are bandwidth or size limits, and how much setup is required.

### 3.1 At a Glance

| Provider | Account? | Free tier | Key limits | Best for |
|---|---|---|---|---|
| **GitHub Pages** | Yes (free) | Unlimited sites, free with a public repository | Published site ≤ 1 GB; soft bandwidth limit of 100 GB per month | Long-lived documentation, text collections, open-source projects |
| **Cloudflare Pages** | Yes (free) | $0 plan with unlimited sites, unlimited static requests, unlimited bandwidth | 500 builds per month on the free plan; Git-based or drag-and-drop deployment | High-traffic or unpredictable-traffic static sites; global CDN performance |
| **Netlify** | Yes (free) | Free plan with a monthly credit allowance | 100 GB/month bandwidth on the free tier (credit-based on newer plans) | Teams that want forms, functions, and deploy previews |
| **Vercel** | Yes (free) | Hobby plan, free | Usage caps on the Hobby tier | Front-end frameworks and performance-sensitive projects |
| **BrewPage** | No signup required | Publish instantly | File and site size limits; sites have a TTL (1–30 days by default, 90 with a profile token) | Instant, disposable sharing of small files or simple pages |

### 3.2 Where Each Host Sits

```mermaid
quadrantChart
    title Free static hosts by setup effort and longevity
    x-axis Low setup effort --> High setup effort
    y-axis Temporary --> Permanent
    quadrant-1 Durable, feature-rich
    quadrant-2 Durable, simplest
    quadrant-3 Instant, temporary
    quadrant-4 More involved, less permanent
    GitHub Pages: [0.35, 0.88]
    Cloudflare Pages: [0.55, 0.83]
    Netlify: [0.62, 0.68]
    Vercel: [0.72, 0.62]
    BrewPage: [0.08, 0.12]
```

> [!info] Reading the chart
> Positions are *indicative*, not measured benchmarks—a thinking aid based on the table above. Up means better suited to a lasting collection; right means more setup or features to manage.

### 3.3 What “Free” Actually Means

Two observations follow from the table.

> [!warning] First, “unlimited” is often a soft promise
> GitHub Pages, for example, documents a **1 GB** published-site size limit and a **100 GB per month** soft bandwidth limit. GitHub does not hard-meter every request; if usage becomes heavy enough to be a problem, it may contact the owner and ask them to reduce usage or move to a CDN. For a collection of flat text documents, 1 GB and 100 GB/month are far beyond what you are likely to need: plain text is extremely compact.

> [!example] How far GitHub Pages’ limits go for plain text
> Assume a text document is about **10 KB** and a typical image-heavy web page is about **2 MB** (roughly 200× larger):
>
> | GitHub Pages limit | 10 KB text document | 2 MB image-heavy page |
> |---|---|---|
> | Site size: 1 GB | ≈ 100,000 documents | ≈ 500 pages |
> | Bandwidth: 100 GB per month | ≈ 10 million views | ≈ 50,000 views |
>
> *Rounded illustration using 1 GB = 1,000,000 KB. Real file sizes vary.*

> [!tip] Second, “simplest” depends on your time horizon
> - **A few days, no account:** a no-signup service like BrewPage can be the fastest path.
> - **A stable, long-lived collection:** **GitHub Pages** or **Cloudflare Pages** are the more appropriate free choices. Both require an account, but the setup is small and the result is durable.

### 3.4 Which Host Should You Pick?

> [!success] Recommendation for a lasting text collection
> **GitHub Pages is the simplest free path that combines permanence, zero cost, and minimal configuration.** It requires a free GitHub account and a public repository, and it serves static files directly from that repository. **Cloudflare Pages** is also excellent and has the advantage of unlimited bandwidth, but its free-tier build limit and slightly more involved dashboard make it a better choice once you expect traffic or want global CDN performance.

```mermaid
flowchart TD
    START(["You want to publish flat text files for free"]) --> Q1{"Need it available<br/>long-term?"}
    Q1 -->|"No — just a few days"| BP["⚡ BrewPage<br/>No signup, instant link<br/>Caveat: TTL of 1–30 days by default<br/>90 days with a profile token"]
    Q1 -->|Yes| Q2{"Expect high or<br/>unpredictable traffic?"}
    Q2 -->|Yes| CF["☁️ Cloudflare Pages<br/>Unlimited bandwidth and static requests<br/>500 builds per month on the free plan"]
    Q2 -->|No| Q3{"Need forms, functions,<br/>or deploy previews?"}
    Q3 -->|Yes| NL["🧰 Netlify<br/>Free plan with monthly credit allowance<br/>100 GB per month bandwidth"]
    Q3 -->|No| Q4{"Mainly a front-end<br/>framework project?"}
    Q4 -->|Yes| VC["▲ Vercel<br/>Free Hobby plan<br/>Usage caps apply"]
    Q4 -->|"No — it's a text collection"| GH["✅ GitHub Pages<br/>The simplest free path<br/>for a lasting text collection"]
```

---

## Part 4: The Simplest Free Path — GitHub Pages Step by Step

> [!abstract] Part 4 in one line
> Put your files in a ==public GitHub repository==, switch on Pages to deploy from the `main` branch root, then share the URL it gives you.

This walkthrough assumes you have a folder of flat text documents on your computer. The goal is to make them available at a public URL such as `https://your-username.github.io/your-repo/`.

```mermaid
flowchart LR
    S1["1 · Prepare files"] --> S2["2 · Create a public repo"] --> S3["3 · Upload files"] --> S4["4 · Enable Pages"] --> S5["5 · Verify and share"]
    S4 -. "Deploy takes a few minutes" .-> LIVE["🌍 Live at<br/>your-username.github.io/your-repo/"]
    S5 --> LIVE
```

**Your progress tracker** (tick these off as you go):

- [ ] **Step 1:** Prepare your files
- [ ] **Step 2:** Create a GitHub account and a public repository
- [ ] **Step 3:** Upload your files
- [ ] **Step 4:** Enable GitHub Pages
- [ ] **Step 5:** Verify and share

### Step 1: Prepare Your Files

Create a folder for your collection. ==The folder structure becomes the URL structure.== For example:

```text
my-texts/
├── index.html          (optional but recommended)
├── notes/
│   ├── chapter1.txt
│   └── chapter2.txt
└── reference/
    └── glossary.txt
```

| File in your repository | Public URL (project site named `my-texts`) |
|---|---|
| `index.html` | `https://your-username.github.io/my-texts/` |
| `notes/chapter1.txt` | `https://your-username.github.io/my-texts/notes/chapter1.txt` |
| `notes/chapter2.txt` | `https://your-username.github.io/my-texts/notes/chapter2.txt` |
| `reference/glossary.txt` | `https://your-username.github.io/my-texts/reference/glossary.txt` |

If you include an `index.html`, it can be as simple as a page that links to your text files. This gives visitors a starting point, but it is not strictly required for the files to be reachable by direct URL. GitHub Pages will serve any file in the repository; an `index.html` at the root simply makes the site navigable from the base URL.

> [!tip] Keep paths exactly as you want to see them in URLs
> Upload `notes/chapter1.txt` inside a folder named `notes`, and the file is served at `/notes/chapter1.txt` relative to the site root.

### Step 2: Create a GitHub Account and a Public Repository

Sign up for a free GitHub account if you do not already have one. Then create a new **public** repository. ==The public requirement is important:== free GitHub Pages hosting is available for public repositories.

You have two naming choices:

| Choice | Repository name | Public URL | Good to know |
|---|---|---|---|
| **Project site** (recommended for text collections) | Anything you like, e.g. `my-texts` | `https://your-username.github.io/my-texts/` | Descriptive; you can have many project sites |
| **User site** | Exactly `your-username.github.io` | `https://your-username.github.io/` | Shortest possible URL, but only one per account |

For a collection of text documents, a project site with a descriptive repository name is usually the simplest.

> [!warning] Public repository = public files
> Once deployed, anyone with the URL can read every file in the repository. Never include secrets, credentials, or private notes.

### Step 3: Upload Your Files

| Method | Best when | Setup needed |
|---|---|---|
| **GitHub web interface** (drag and drop your folder or files into the repository) | Your collection is static and you want the simplest route | None beyond a browser—no local Git setup |
| **Git from the command line** | You already have Git installed or want version history | Git installed locally |

The web interface is sufficient for a static collection and avoids any local Git setup. Make sure your files are in the repository exactly as you want them to appear in URLs. If you upload a folder named `notes` containing `chapter1.txt`, the file will be served at `/notes/chapter1.txt` relative to the site root.

### Step 4: Enable GitHub Pages

> [!info] GitHub Pages is off by default
> New repositories do not publish a site until you turn Pages on in the settings.

Follow this click path inside your repository:

1. Go to **Settings** → **Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the **`main`** branch (or whichever branch contains your files).
4. Select the root folder (**`/ (root)`**) as the source.
5. **Save** the configuration.

```mermaid
flowchart LR
    A["Repository"] --> B["Settings"] --> C["Pages"] --> D["Build and deployment:<br/>Deploy from a branch"] --> E["Branch: main<br/>Folder: / (root)"] --> F["Save"]
    F --> G["GitHub publishes your site<br/>usually within a few minutes"]
```

After you save, GitHub will begin publishing your site. The live URL is displayed in the Pages settings; for a project site, it will be of the form `https://your-username.github.io/your-repo/`. ==Deployment usually completes within a few minutes.== Once it does, anyone with the URL can access your files.

### Step 5: Verify and Share

Open the URL in a browser. Navigate directly to one of your text files by appending its path, for example:

```text
https://your-username.github.io/my-texts/notes/chapter1.txt
```

- [ ] The base URL `https://your-username.github.io/my-texts/` loads (showing `index.html` if you added one).
- [ ] Appending `notes/chapter1.txt` shows the text file.
- [ ] You have shared the URL with your intended readers.

> [!success] If the file appears, your collection is publicly available
> You can now share that URL with others.

### No-Signup Alternative: BrewPage

> [!tip] Need it even faster and only temporarily?
> If your need is temporary and you want to avoid creating an account, a service like **BrewPage** allows you to drag and drop files and receive a shareable link immediately, with no signup. The trade-off is that sites have a **time-to-live (TTL)** by default, and the size limits are much smaller. For a permanent or long-lived collection, ==GitHub Pages remains the better free choice==.

---

## Part 5: Key Takeaways and Common Pitfalls

### Key Takeaways

> [!summary] The module in four lines
> 1. **Mechanics:** the core protocols for static content are **DNS (name → IP)**, **TCP/IP (reliable packet delivery)**, and **HTTP (request → file response)**. When you use a static host, the provider handles all of them for you.
> 2. **Static site:** just files. Your flat text documents already fit this model; you do not need a server or a database.
> 3. **Free hosting:** genuinely free because serving static files is cheap. The main constraints are ==size and bandwidth limits, not cost==.
> 4. **Pick a host:** **GitHub Pages** is the simplest permanent, free, minimal-setup path for flat text; **Cloudflare Pages** is stronger for unlimited bandwidth and global CDN performance; **BrewPage** is fastest for instant, no-signup sharing, with TTL limits.

```mermaid
flowchart LR
    U["🔗 Public URL"] --> D["DNS<br/>name → IP"] --> T["TCP + TLS<br/>reliable, encrypted"] --> H["HTTP GET<br/>/notes/chapter1.txt"] --> P["GitHub Pages<br/>returns the file's bytes"] --> R["📄 Your text appears"]
```

### Common Pitfalls to Avoid

| Pitfall | What goes wrong | How to avoid it |
|---|---|---|
| **Forgetting the `index.html`** | Without an entry file, visitors who go to the base URL may see a file listing or a 404. An index page is not strictly required for direct file URLs, but it makes the collection much easier to browse. | Add a simple `index.html` that links to your text files. |
| **Case sensitivity** | GitHub Pages (and most static hosts) treats file paths as case-sensitive: `Notes/Chapter1.txt` and `notes/chapter1.txt` are different paths. | Keep your naming consistent—pick a style and stick to it. |
| **Assuming “unlimited” means unlimited** | GitHub Pages has a 1 GB site-size limit and a 100 GB/month soft bandwidth limit. Plain text collections are extremely unlikely to approach these, but very large binary files or unexpectedly high traffic could trigger the soft limit. | Keep your collection as plain text and avoid large binary files. |
| **Publishing private information** | Once deployed, anyone with the URL can read every file in the repository. | Never include secrets, credentials, or private notes in a public repository. |

### Plain-Language Glossary

| Term | Plain-language meaning |
|---|---|
| **IP address** | A number that identifies where a device can be reached on the public internet. |
| **DNS** | The internet’s phone book: turns a human-readable name like `example.com` into an IP address. |
| **Recursive resolver** | The helper—usually run by your ISP or a public resolver—that looks up DNS answers on your computer’s behalf and caches them. |
| **TLD server** | The nameserver for a top-level domain such as `.com` or `.org`. |
| **Authoritative nameserver** | The nameserver holding the definitive DNS record for a specific domain. |
| **Packet** | A small chunk of data labeled with sender and receiver information. |
| **Router** | A device that forwards individual packets toward their destination without needing to understand the whole conversation. |
| **TCP** | The protocol that makes delivery reliable: it connects, checks for errors, retransmits losses, and reassembles data in order. |
| **HTTP / HTTPS** | The request–response protocol browsers and web servers use; HTTPS is the encrypted version. |
| **TLS handshake** | The exchange that sets up encryption for an HTTPS connection. |
| **Static site** | Files delivered exactly as stored—no server-side program, database, or per-visitor logic. |
| **CDN** | Content delivery network: a geographically distributed set of servers that delivers content from locations closer to visitors. |
| **TTL (time to live)** | How long a temporary site stays online before expiring (BrewPage: 1–30 days by default, 90 with a profile token). |
| **Repository (repo)** | A project folder hosted on GitHub; for a project site, its name becomes part of your public URL. |

### Test Yourself

> [!question]- 1. Which three protocol jobs happen before the browser can show your text file?
> **DNS** turns the hostname into an IP address, **TCP** (plus **TLS** for HTTPS) opens a reliable, encrypted connection, and **HTTP** asks for the path and receives the file bytes.

> [!question]- 2. Why can static hosting be free when a database-backed app usually is not?
> A static host only maps a URL path to a stored file and sends the bytes back. There is no server code to run, no database to query, and no per-visitor work, so serving files is cheap.

> [!question]- 3. Your file `notes/chapter1.txt` is in a project repository named `my-texts`. What is its public URL?
> `https://your-username.github.io/my-texts/notes/chapter1.txt`

> [!question]- 4. When is BrewPage a better choice than GitHub Pages—and what is the catch?
> When you need to share something immediately for a short time and do not want to create an account. The catch: BrewPage sites expire (TTL of 1–30 days by default, 90 with a profile token) and have smaller size limits.

> [!question]- 5. Why might `Notes/Chapter1.txt` fail with a 404 when your file is `notes/chapter1.txt`?
> GitHub Pages and most static hosts treat paths as case-sensitive, so those are two different paths. Match the exact case of every folder and file name.

---

### Where to Go Next

With those mechanics in place, your collection of flat text documents can be published for free, with no server administration, and remain available at a stable public URL. The next time someone visits `https://your-username.github.io/your-repo/notes/chapter1.txt`, the request will flow through **DNS → TCP/IP → HTTP** exactly as described in [[#Part 1: The Mechanics — What Happens When Someone Visits Your Content|Part 1]], and a GitHub Pages server will simply return the bytes of the file you uploaded.
