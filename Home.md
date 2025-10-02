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
3. **[Configure Authentication](EpicDashboardSetup#step-2-enable-epic-account-services)**
4. **[Create Client Credentials](EpicDashboardSetup#step-3-create-clients-and-policies)**
5. **[Enable Game Services](EpicDashboardSetup#step-4-set-up-game-services)**
6. **[Integrate GodotEOS](EpicDashboardSetup#godoteos-integration)**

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

## EOS Integration Progress

| Subsystem | Status | Description |
|-----------|--------|-------------|
| [Platform](Platform) | ✅ Core | Foundation for all EOS operations |
| [Authentication](Authentication) | ✅ Ready | Login/logout and user management |
| [User Info](UserInfo) | ✅ Ready | User profile data caching |
| [Friends](Friends) | ✅ Ready | Social friend management |
| [Achievements](Achievements) | ✅ Ready | Achievement and stats system |
| [Leaderboards](Leaderboards) | ✅ Ready | Competitive ranking system |
| Presence | 🔄 Planned | User online status |
| Reports | 🔄 Planned | Player reporting functionality |
| Metrics | 🔄 Planned | Telemetry and analytics |
| TitleStorage | 🔄 Planned | Cloud-based title storage |
| UI | 🔄 Planned | Epic Games overlay UI |
| AntiCheat | 📅 Future | Anti-cheat systems |
| Sessions | 📅 Future | Multiplayer session management |
| Lobby | 📅 Future | Lobby matchmaking |
| Invites | 📅 Future | Custom invitation system |
| Mods | 📅 Future | Modding support |

---

## Planned Features

### High Priority (Easy to Implement)
These interfaces are planned for near-term development due to their relatively straightforward implementation:

- **Presence** — User online status and presence information
- **Reports** — Player reporting functionality
- **Metrics** — Telemetry and analytics data submission
- **TitleStorage** — Cloud-based title storage
- **UI** — Epic Games overlay UI integration

### Future Development (Complex)
These interfaces require more complex implementation and are planned for later phases:

- **AntiCheat** — Anti-cheat client and server systems
- **Sessions** — Multiplayer session management
- **Lobby** — Lobby-based matchmaking system
- **Invites** — Custom invitation system
- **Mods** — Modding support and management

---

## Contributing

This documentation is maintained alongside the GodotEOS project. For questions, issues, or contributions:

- **Issues**: Report bugs or request features
- **Pull Requests**: Submit documentation improvements


*Built with ❤️ for the Godot community*

