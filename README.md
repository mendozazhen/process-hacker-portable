<h1 align="center">Process Hacker Portable - Process Tree, Handle and Network Inspector on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ff8c00?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Process Hacker Portable, process explorer, handle viewer, network connections monitor, no install</i></p>

<p align="center"><img src="./assets/cover.png" alt="Process Hacker Portable on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Setup on Windows 10/11</h2>
​
<p align="center">
  <a href="https://mendozazhen.github.io/process-hacker-portable/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A Windows systems administrator who has carried Process Hacker Portable on a USB stick for about six years. The work is mostly incident triage on client servers: identifying which process is hogging a handle, where a socket leads, and what a parent process spawned.

## Opening question

> Q: What does a typical first five minutes with Process Hacker Portable look like for you?

It always starts at the process tree. I sort by private bytes, then follow the parent chain to see what actually launched the offender. The tree pane with its colour coding tells me more in ten seconds than Task Manager does in a minute. Then I right-click for properties and start digging.

## On the workflow

> Q: How do you start a session, before you have found anything suspicious?

I open the Processes view and enable the column set I keep saved, mostly private bytes, thread count, and command line. The command line column alone justifies the tool. The executable is on the stick, so there is nothing to set up on the client machine; I just dock the window and work.

> Q: What do you reach for in the middle of an investigation?

Handles. If a file will not delete because something is holding it, or a service is stuck, I use the lower pane set to Handles and filter by name. The "close handle" option has saved more than one maintenance window. For network questions I switch the pane to Network and read the remote endpoints directly.
​
> Q: How does a session usually end for you?

I copy the relevant rows and export the process or handle list for the ticket, then leave the report with the client's IT team. The stack trace and token details go into my notes. I never leave the tool running on a server; a clean close and the stick comes out.

## Hot takes

| Topic | Hot take |
|---|---|
| Process tree | worth learning early |
| Handle search | best kept at defaults |
| Kernel mode | overrated for everyday triage |
| Column presets | worth setting up once |
| Notifications | noisy if left on |

## Closing question

> Q: What would you tell someone starting with Process Hacker Portable today?

Add the command line column to your process view on day one and never remove it. It answers half the questions you would otherwise ask the user. Everything else, handles, network, tokens, can wait until you need it. Start there and the rest of the tool becomes obvious.

## Notes

Process Hacker Portable is an independent, portable build of the Process Hacker open source project. Windows is a trademark of Microsoft Corporation. This page is not affiliated with or endorsed by Microsoft or the upstream Process Hacker maintainers.

<!-- m:9485cdf2d3 -->
