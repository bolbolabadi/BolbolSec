# Fake Minecraft Mod Steals Session Tokens and Deploys Windows Infostealer

![Fake Minecraft Mod Steals Session Tokens and Deploys Windows Infostealer](https://cybersecuritynews.com/wp-content/uploads/2026/11/Fake-Minecraft-Mod-Steals-Players-Session-Tokens-and-Deploys-Python-Infostealer.webp)

## Executive Summary

A fake Minecraft mod called `Farmutils-Loader.jar` is masquerading as a library for the Fabric mod loader. According to SonicWall Capture Labs, the Java archive can execute when opened directly or when Minecraft loads it through Fabric. On affected Windows systems, it reads Minecraft session information from memory, retrieves command-and-control infrastructure through a Polygon smart contract, downloads a second stage disguised as a PNG image, and runs it with a bundled Python interpreter.

The stolen session data includes the player's username, unique account identifier, and Minecraft services access token. The token is not the Microsoft password, but it may permit session hijacking until it expires, typically about 24 hours. SonicWall did not recover the second stage, so its exact collection targets remain unknown.

The incident represents a trusted-software distribution and malicious-code execution problem rather than a vulnerability in Minecraft or Fabric. No legitimate product version or security-control bypass was identified.

## How the Loader Operates

`Farmutils-Loader.jar` copies metadata commonly associated with Fabric libraries, making a superficial review of the archive less likely to expose the deception. Its Java classes use unusual names and reconstruct concealed text while running.

There are two reported execution paths:

- Minecraft loads the malicious library through Fabric.
- A user double-clicks the JAR, allowing it to execute without an active game session.

After initialization, the loader collects the Minecraft username, account identifier, and services access token. It then starts a background process outside the game and queries a smart contract on the Polygon blockchain for its command-and-control server. This technique, known as EtherHiding, allows the operator to change the infrastructure address without distributing a new JAR.

In SonicWall's testing, the contract returned the same domain embedded in the loader as a fallback. The reported indicators are:

- `Farmutils-Loader.jar`
- `thisisafalsepositive[.]st`
- Polygon contract `0x9c0a507300fd902787bb193d80fca5ce6e1bff9a`
- `/shard/prefireMc`
- `/cdn/v2/9f4e7a2c1b8d.png`
- `/shard/submitMinecraftLog`
- `X-Edge-Cache-Revalidate: stale-if-error`
- `X-Runtime-Env: jre-embedded`

Because the contract can return a different address, blocking the listed domain alone does not eliminate the possibility of future contact with the infrastructure.

## The Second Stage

The command-and-control server is designed to return a file that appears to be an ordinary PNG image. SonicWall reports that the payload contains a bundled Python interpreter and an infostealer script. The loader extracts both components into a Windows directory and launches the script without requiring Python to be installed separately.

The loader also gathers Minecraft and runtime logs for the operator. However, researchers did not recover the second stage, leaving its precise targets and final capabilities unconfirmed.

This distinction is important. Other reporting has described Minecraft infostealers that collected browser passwords and cookies, but the available evidence does not establish that the SilentNet payload reviewed here performs those actions. Assigning those specific capabilities to this sample would exceed the available evidence.

## Why Deleting the JAR May Be Insufficient

Removing `Farmutils-Loader.jar` or closing Minecraft may not stop an infection that has already progressed. The loader can deploy files and launch the Python-based program in a Windows directory. Deleting only the original archive may therefore leave the active payload, collected logs, or other artifacts in place.

Affected devices should be disconnected from the network, scanned with updated security tooling, and checked for files and processes created by the loader. Account activity should also be reviewed from a clean device. Where appropriate, investigators should preserve relevant evidence before removing artifacts so that persistence mechanisms introduced by the unrecovered second stage can be assessed.

## Scope and Distribution Uncertainty

SonicWall reported more than 1,200 SilentNet samples observed in the wild. That figure applies to the malware family and does not represent the number of devices infected by `Farmutils-Loader.jar`.

The route through which this particular loader reached players remains unknown. Earlier malicious-mod campaigns used YouTube videos and manipulated search results, but those cases do not establish how `Farmutils-Loader.jar` was distributed. The core attack nevertheless depends on a user obtaining and executing a JAR that falsely presents itself as a trusted Fabric library.

No affected Minecraft or Fabric version was identified. The relevant attack surface is the mod ecosystem and the trust players place in third-party libraries and archives.


#Minecraft #Fabric #SilentNet #EtherHiding #Infostealer #SupplyChainSecurity