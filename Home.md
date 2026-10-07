# FORGE GameSheets BETA

**Collect. Create. Print. Play. Or Go Live with LiveSheets.**

FORGE GameSheets is a self-hosted home for printable game resources, custom GameSheets, and temporary live scoring. Organize and search PDF rulebooks, score sheets, player aids, and print-and-play files; design new structured sheets; and share compatible sheets as interactive LiveSheets across devices. Source PDFs remain yours and are not modified by the application.

## What you can do

- **Collect and find:** Browse your existing game folders as a searchable library. Preview PDFs and images, organize games by category, and download original files.
- **Create and print:** Design portable FGS GameSheets, then export a PDF or an editable `.fgs` file.
- **Play live:** Use compatible saved sheets for temporary scoring across devices without changing the reusable source.
- **Manage a collection:** Add artwork and links, and optionally use BoardGameGeek matching, QR-linked Reprints, and local accounts.

FORGE GameSheets is in beta. See the [[README](https://github.com/natsteff/forge-gamesheets#readme)] for its current boundaries and development information.

## Getting started

### First: do you need the full application?

If you only want to design and export GameSheets, try [[FGS Studio](https://natsteff.github.io/FGS-Studio/)]. It runs in your browser without installing the self-hosted application.

Choose the full FORGE GameSheets application when you also want a searchable library of your own game files, saved Designer drafts, and the option to add collection and shared-use features.

### Choose where it runs

**On your workstation:** Run FORGE GameSheets with Docker on the computer you use to browse your library. This is a straightforward way to try the full application. The default setup is available only on that computer.

**On a dedicated or shared server:** Run Docker on a computer that stays on and make FORGE GameSheets available to devices on your trusted private network. This is the recommended long-term approach for a household or shared collection. If your game library already lives on a NAS, mount it on the Docker host and give the container read-only access to it. Keep FORGE GameSheets’ writable application data in a separate location and back up both.

A NAS is helpful, not required. You can begin with a local library directory and change storage locations later. FORGE GameSheets does not mount or sign in to a NAS itself; the host must have that storage mounted and available.

The [[deployment guide](https://github.com/natsteff/forge-gamesheets/blob/main/docs/deployment.md)] provides the actual installation commands, storage permissions, and network settings. Follow that guide rather than treating this page as a substitute for installation instructions.

### Start with the basics

You can start with game folders, a readable library, and a separate writable data directory. Scan the library, browse your games, and open or download resources. BoardGameGeek integration is optional. Local accounts and sign-in are also optional.

Without accounts, **everyone who can reach the application has trusted-operator access**. Keep that setup on your own workstation or a network where every person with access is trusted. Do not expose it directly to the public internet.

If you have an existing NAS library, using it as a host-mounted, read-only source is a good starting point: your files remain where they are, while FORGE GameSheets keeps its index and generated data separately. See [[using the resource library](https://github.com/natsteff/forge-gamesheets/blob/main/docs/LIBRARY_GUIDE.md)] for folder organization and rescanning.

### Add features when you need them

- **Share with distinct roles:** Plan HTTPS access, then enable local accounts for Admin, Contributor, and Reader roles. Read [[Accounts and QR access](https://github.com/natsteff/forge-gamesheets/blob/main/docs/ACCOUNTS.md)] before activating sign-in.
- **Enrich game entries:** Add BoardGameGeek links manually, or configure an approved API token for optional matching and metadata. See [[BGG API setup](https://github.com/natsteff/forge-gamesheets/blob/main/docs/BGG_API.md)].
- **Create and play:** Use [[Sheet Designer and LiveSheets](https://github.com/natsteff/forge-gamesheets/blob/main/docs/SHEET_DESIGNER.md)].
- **Print QR-linked copies:** Learn how [[Reprints work](https://github.com/natsteff/forge-gamesheets/blob/main/docs/LIBRARY_GUIDE.md#view-print-and-reprint)].
- **Protect your work:** Back up both the original library and the separate application-data directory. See [[Backup and recovery](https://github.com/natsteff/forge-gamesheets/blob/main/docs/BACKUP_AND_RECOVERY.md)].

## Frequently asked questions

**Do I need a NAS?**

No. A local folder works. If you already have a NAS, mount the library on the Docker host and keep its container access read-only.


**Do I need BoardGameGeek or an account?** 

No. Both are optional. A basic trusted installation works without either.


**Will a scan change my PDFs?** 

No. The library files remain the source of truth. FORGE GameSheets indexes them and keeps its own writable data separately.


**Can I use it from a phone or tablet?**

Yes, when the server is intentionally reachable from that device on a trusted network. Follow the deployment and account guidance before expanding access.


**What is the difference between FGS Studio and FORGE GameSheets?** 

FGS Studio is the browser-only Sheet Designer. The full application adds the self-hosted game-resource library and other collection features.


**Can I put this on the public internet?** 

Direct public exposure is not recommended. FORGE GameSheets includes user accounts and security controls, but it has not undergone an independent penetration test, and there is no guaranteed security-update schedule appropriate for an internet-facing service. Those controls should not be treated as proof that public deployment is safe. Do not forward the application port from your router. Remote access through a properly secured VPN is an option if you understand and accept responsibility for configuring, updating, and protecting the VPN, host, and application. See the [[deployment guide](https://github.com/natsteff/forge-gamesheets/blob/main/docs/deployment.md)] for the supported access boundaries.


**Can I use my existing folder structure?** 

Yes, if each game has a folder directly inside your library folder. You can organize files in subfolders beneath each game. Files placed directly in the library root are not indexed as game resources.

If your collection is not grouped by game yet, create an Unsorted/ folder inside the library and place those files there. FORGE treats Unsorted like any other game folder. As you organize the collection, move files into game folders and rescan.

TIP - An AI assistant could help identify likely games from filenames or document contents and generate a proposed sorting plan or local script. Back up the library first, review every proposed destination, and run the script in preview or dry-run mode before allowing it to move files. Consider privacy and usage rights before sharing documents with a cloud AI service.

FORGE scans the folders you provide; it does not rename, move, or edit your source files. In the standard Docker setup, the resource library is mounted read-only. FORGE stores its database, settings, saved GameSheets, and other managed data in a separate writable directory. See the [[library guide](https://github.com/natsteff/forge-gamesheets/blob/main/docs/LIBRARY_GUIDE.md)] for examples.


**When do I need to rescan?** 

FORGE scans the library when it starts. It needs another scan to notice files you add, move, change, or remove. Editing a game’s title, categories, links, or other information inside FORGE does not require one.

**Auto Rescan Mode** defaults to **Disabled (Manual ONLY)**, so select **Rescan library** after changing library files. **Automatic local-change detection only** starts a scan when FORGE receives a filesystem change event, but has no scheduled fallback; some NAS mounts do not report these events. The timed options—15 minutes, 30 minutes, 1 hour, 8 hours, or 24 hours—use change detection and schedule a scan when no event arrives.

Before applying any index changes, FORGE checks how many games and resources appear missing. If either reaches 10%, it applies none of that scan’s changes and asks you to review the removals. Check that your NAS mount is available before confirming. Scans never delete your source files.




**What do I need to back up?**

Back up two locations: your **source library** and FORGE’s **complete application-data directory**. The library contains your original resources. Application data contains saved Designer drafts, uploaded artwork, and the database that holds settings, accounts, categories, links, and other organization.

A metadata export contains only selected information; it is not a substitute for either backup. For a consistent filesystem copy of application data, stop FORGE first. See [[Backup and recovery](https://github.com/natsteff/forge-gamesheets/blob/main/docs/BACKUP_AND_RECOVERY.md)](https://github.com/natsteff/forge-gamesheets/blob/main/docs/BACKUP_AND_RECOVERY.md).


**Are GameSheets private to each account?** 

No. Saved Sheet Designer drafts are shared across the installation, including when accounts are enabled. People with Designer access work with the same saved sheets; they are not kept in separate personal libraries. Back up application data, and export important `.fgs` sheets separately before substantial shared edits or deletion.


**Are games included?** 

No. FORGE does not include playable games or a preloaded game catalog. It creates game entries from the folders in the library you provide.


**Are PDFs included?** 

No. FORGE does not bundle rulebooks, score sheets, or other game-resource PDFs. You provide files you have the right to use. FORGE indexes them without changing the originals.
