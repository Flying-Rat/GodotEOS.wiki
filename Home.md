# GodotEOS Wiki

Welcome to the **GodotEOS documentation**! This wiki provides comprehensive documentation for the GodotEOS GDExtension, which integrates Epic Online Services (EOS) with Godot Engine.

---

## Overview

GodotEOS is a GDExtension that provides **seamless integration** between Godot Engine and Epic Online Services, enabling developers to implement online features such as authentication, achievements, leaderboards, and social features in their Godot games.

---
## 🚀 Getting Started

Before diving into the specific subsystems, make sure you have:

- ✅ **Godot Engine 4.x** installed
- ✅ **Epic Online Services SDK** configured
- ✅ **GodotEOS GDExtension** properly set up in your project
- 📋 **[Epic Dashboard Setup](EpicDashboardSetup)** - Complete EOS product configuration guide

### Quick Setup Checklist

1. **[Create Epic Developer Account](https://dev.epicgames.com/portal/)**
2. **[Set up your EOS Product](EpicDashboardSetup#step-1-create-your-product)**
3. **[Configure Authentication](EpicDashboardSetup#step-2-set-up-epic-account-services)**
4. **[Create Client Credentials](EpicDashboardSetup#step-3-set-up-clients-and-policies)**
5. **[Enable Game Services](EpicDashboardSetup#step-4-set-up-game-services)**
6. **[Integrate GodotEOS](EpicDashboardSetup#step-9-godoteos-integration)**

---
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

---

## Documentation Notes

Each subsystem page documents:

- **Supported API surface** — What functionality is currently implemented
- **Usage examples** — How to use the subsystem in your Godot project
- **Known limitations** — Current restrictions and unsupported features
- **API reference** — Available methods and properties

Use these pages as a **developer-facing quick reference** for what functionality is available via the `GodotEOS` singleton and underlying subsystems.

---

## Quick Links

| Subsystem | Status | Description |
|-----------|--------|-------------|
| [Platform](Platform) | ✅ Core | Foundation for all EOS operations |
| [Authentication](Authentication) | ✅ Ready | Login/logout and user management |
| [User Info](UserInfo) | ✅ Ready | User profile data caching |
| [Friends](Friends) | ✅ Ready | Social friend management |
| [Achievements](Achievements) | ✅ Ready | Achievement and stats system |
| [Leaderboards](Leaderboards) | ✅ Ready | Competitive ranking system |

---

## Contributing

This documentation is maintained alongside the GodotEOS project. For questions, issues, or contributions:

- **Issues**: Report bugs or request features
- **Pull Requests**: Submit documentation improvements
- **Discussions**: Join community conversations


*Built with ❤️ for the Godot community*
