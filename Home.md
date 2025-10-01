# GodotEOS Wiki

Welcome to the GodotEOS documentation! This wiki provides comprehensive documentation for the GodotEOS GDExtension, which integrates Epic Online Services (EOS) with Godot Engine.

## Overview

GodotEOS is a GDExtension that provides seamless integration between Godot Engine and Epic Online Services, enabling developers to implement online features such as authentication, achievements, leaderboards, and social features in their Godot games.

## Getting Started

Before diving into the specific subsystems, make sure you have:
- Godot Engine 4.x installed
- Epic Online Services SDK configured
- GodotEOS GDExtension properly set up in your project

## Subsystems

The GodotEOS integration is organized into several subsystems, each handling specific aspects of the Epic Online Services functionality:

### Core Systems
- **[Platform](Platform)** — EOS Platform initialization and lifecycle management

### Authentication & User Management
- **[Authentication](Authentication)** — User login/logout, authentication callbacks
- **[User Info](UserInfo)** — User information caching and queries

### Social Features
- **[Friends](Friends)** — Friends list management and friend information
- **[Achievements](Achievements)** — Achievement querying and unlocking
- **[Leaderboards](Leaderboards)** — Leaderboard queries and user score management

## Documentation Notes

Each subsystem page documents:
- **Supported API surface** — What functionality is currently implemented
- **Usage examples** — How to use the subsystem in your Godot project
- **Known limitations** — Current restrictions and unsupported features
- **API reference** — Available methods and properties

Use these pages as a developer-facing quick reference for what functionality is available via the `GodotEOS` singleton and underlying subsystems.
