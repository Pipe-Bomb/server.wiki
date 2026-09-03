# Pipe Bomb Wiki

Pipe Bomb is a self-hosted music streaming platform. You run the server on your own hardware and access your library through a modern web client.

## Pages

### For users

- [[Getting Started]] — install the server, run the setup wizard, add your first library
- [[Libraries]] — what libraries are, how to add and scan them
- [[Playlists]] — regular playlists and smart playlists with filters
- [[Search]] — local search and ephemeral (external) sources
- [[Workflows]] — automating tasks with triggers and steps
- [[Users and Privileges]] — multi-user setup, owner vs admin, per-privilege grants

### For plugin developers

- [[Plugin System]] — architecture overview: what plugins are and what they can register
- [[Plugin Development]] — writing a plugin from scratch
- [[Library Handler]] — exposing a music source to Pipe Bomb
- [[Attribute Source]] — enriching tracks, albums, and artists with metadata
- [[Identifiers]] — linking entities across sources with canonical identities
- [[Ephemeral Sources]] — integrating external catalogs (non-indexed streaming sources)
- [[Search Source]] — providing a search backend
- [[Workflow Steps]] — registering custom triggers and steps
- [[Config Manager]] — per-plugin and per-user configuration

### Reference

- [[Attributes|Attribute Types]] — string, integer, decimal, boolean, buffer
- [[Streaming]] — HLS and raw stream modes
- [[Marketplace]] — hosting and consuming a plugin registry
