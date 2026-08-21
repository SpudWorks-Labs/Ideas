# P2P Dev-Orchestrator

## The Problem
Working on a project across multiple machines or collaborating within a small, trusted team across different networks usually relies on centralized servers. Syncing large projects to a cloud Git just to test locally is pretty slow. Additionally, managing and maintaining static IPs, SSH keys, and dynamic NAT port-forwarding across consumer routers is very tedious, insecure, and error-prone.

## The Solution
A single, self-contained executable for Android and Linux that allows working on projects from any device securely and fast while running locally.

## Core Features
* **Fast File Sync:** Speedy P2P file sync as fast as local network speeds permit.
* **Remote Task Execution:** Allow executing code for working on a remote project.
* **Localized Architect:** Operates entirely without third-party cloud servers.
* **Identity & Allowlists:** Usernames in connected networks for allow-list of command permissions.
* **Basic Chatroom:** Includes a basic chatroom for the developer team to communicate what needs to be done.

## Technical Architecture

### 1. Hybrid Networking Model (Signaling vs. Data)
* **Signaling (Tor Onion Services):** Uses an embedded Tor process for initial peer discovery. This allows for connections to succeed across strict firewalls and eliminates the need for a centralized rendezvous server.
* **Data Transport (Direct UDP Hole Punching):** After discovery, the clients lookup their IP via STUN and commits a UDP hole punch to create a tunnel.
* **Fallback:** If UDP hole punching fails (Symmetric NAT, etc.), data silently falls back to routing over the Tor circuit.

### 2. Security & Authentication Flow
* **PAKE Handshake:** Pairing requires both clients to input a shared, temporary pairing code. Using PAKE to ensures the code is never transmitted in plaintext and prevents brute-force attacks over the network.
* **Usernames & Persistent Keys:** After pairing, clients exchange public keys and set usernames to them. These are stored in a local `known_hosts` registry so future authentications can happen without repairing.
* **Post-Quantum Cryptography:** The UDP tunnel is secured using NIST-standardized PQC algorithms such as ML-KEM for key encapsulation and ML-DSA for signatures.
* **Command Execution Allowlists:** Host clients are able to enforce what commands can and cannot be run by a username.

## Example Pairing Workflow
1. **Node A (Client, user: `dev_laptop`)** Starts a connection and generates a one-time pairing code: `8492`.
2. **Node B (Host, user: `build_server`)** Obtains the connection request and prompts the local user for the matching code.
3. Codes are verified mathematically via PAKE.
4. Public keys and usernames are exchanged and saved locally.
5. The high-speed UDP tunnel opens. Node A safely runs a remote execution: `python main.py`.
