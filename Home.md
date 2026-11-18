# Retail Store — DevOps Wiki

Welcome. This wiki explains **how retail-store is built, shipped, run and watched** on our own servers.
It is written as a **journey**: read the chapters in order and, by the end, you'll understand every part and be ready for your first task.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/journey-dark.svg">
  <img src="images/journey.svg" alt="Journey" width="100%">
</picture>

## Start here
**New to the project?** → [[1. The big picture|01-The-Big-Picture]] and follow the **Next →** link at the bottom of each page. About 60–90 minutes in total.

| Act | Chapters | You will be able to… |
|---|---|---|
| **1 · Understand** | [[1. The big picture|01-The-Big-Picture]] · [[2. The application|02-The-Application]] · [[3. The machines|03-The-Machines]] | explain the system on a whiteboard |
| **2 · Toolbox** | [[4. Tools and why|04-Tools-and-Why]] · [[5. Environments|05-Environments]] | say why each tool exists |
| **3 · Ship a change** | [[6. Git workflow|06-Git-Workflow]] · [[7. Build (CI)|07-Build-CI]] · [[8. Deploy (GitOps)|08-Deploy-GitOps]] | take code from a branch to prod |
| **4 · Run it** | [[9. The platform|09-The-Platform]] · [[10. Secrets|10-Secrets]] · [[11. Monitoring|11-Monitoring]] · [[12. When things break|12-When-Things-Break]] | operate and fix it |
| **5 · Contribute** | [[13. Your first task|13-Your-First-Task]] | ship your first change |

**Reference:** [[Team and Tasks|Team-and-Tasks]] · [[Glossary]]

## Four rules that never change
> [!IMPORTANT]
> 1. **Nothing secret in git.** Both repos are public.
> 2. **Every change is a PR linked to an issue** (`Closes #N`).
> 3. **Prod is never automatic.** A person opens the gate in Liveflow.
> 4. **If you did it by hand, put it in code or in the runbook.**
