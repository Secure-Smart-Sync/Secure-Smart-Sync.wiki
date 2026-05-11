### Welcome to the Secure Smart Sync Wiki

This wiki exists to provide a deeper understanding of Secure Smart Sync as a project and ecosystem.

It covers the story behind why Secure Smart Sync was created, how the system works, the problems it was built to solve, its architectural philosophy, current capabilities, future plans, and the broader ecosystem built around it.

For setup guides and user documentation, visit the official website or explore the documentation folder in the repository.
For deeper technical understanding of the plugin’s internal engineering systems, architecture, and implementation details, explore the engineering documentation.

This wiki only acts as a long-term record of the project’s evolution while providing broader context and a detailed overview of Secure Smart Sync as a whole.

#### What is Secure Smart Sync?

Secure Smart Sync (SSS) is an open-source, privacy-focused Obsidian plugin that allows users to sync their vault across devices using cloud infrastructure they control.

Instead of relying on centralized platforms to store your notes, SSS uses your own Cloudflare R2 bucket as the storage layer while handling synchronization automatically across devices. If encryption is enabled, your files are encrypted before leaving your device, ensuring that your notes remain private and fully under your control.

The philosophy behind Secure Smart Sync is simple: your notes should belong to you. Not to a platform, not to a subscription service, and not to an ecosystem designed to make leaving difficult.

#### Why was it created?

Secure Smart Sync was not built in a single attempt.

Before SSS existed, there were multiple earlier experiments that tried solving the same problem. Two of the most prominent were **Seamless Git Backup** and **Direct GitHub Sync**.

Both projects attempted to answer a deceptively difficult question:

How do you sync files across devices in a way that is reliable, secure, affordable, and fully under user control?

Each attempt solved part of the problem while exposing new limitations.

Git-based workflows could become frustrating for non-technical users. Traditional cloud solutions often required trusting third-party platforms with personal notes. Subscription models introduced recurring costs. Many existing solutions also created forms of vendor lock-in where users slowly lost control over their own data.

Secure Smart Sync was built as a response to those tradeoffs.

The goal was to create a syncing system that feels seamless in daily use while preserving privacy, ownership, and long-term reliability.



#### How Secure Smart Sync Works

Secure Smart Sync uses your Cloudflare R2 credentials to create a centralized storage space in the cloud that you control.

Every device connected to the plugin using those credentials shares the same storage location. This shared cloud storage is referred to as **remote**.

The files stored inside your Obsidian vault on your device are referred to as **local**.

When a sync happens, the plugin does not rely on blind assumptions like many traditional syncing systems.

Instead, it compares three separate states before making any sync decision: the current state of your local vault, the current state of your remote storage, and a previous sync snapshot that records what existed during the last successful sync.

This allows the plugin to understand what actually changed before performing uploads, downloads, deletions, or conflict handling.

This system is called the **Three-Way Diff Engine**, and it acts as the core decision-making layer of Secure Smart Sync.

If encryption is enabled, your files are encrypted before being uploaded, ensuring that your cloud storage provider cannot read your notes.

Secure Smart Sync also uses additional internal systems such as device coordination layers, cryptographic pipelines, and encrypted relay systems to improve reliability and reduce onboarding friction.

These systems work quietly in the background so syncing feels simple during daily use.

If you're interested in the deeper technical implementation behind these systems, you can explore the **Core Architecture documentation**.