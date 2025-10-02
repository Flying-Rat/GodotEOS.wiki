# 🛠️ Epic Online Services Dashboard Setup Guide

> **Location**: [Epic Games Developer Portal](https://dev.epicgames.com/portal/)

This guide provides **step-by-step instructions** for setting up your Epic Online Services (EOS) product in the Epic Games Developer Portal. This is required before you can use GodotEOS in your game.

---

## 📋 Prerequisites

Before you begin, ensure you have:

- ✅ **Epic Games Developer Account** - [Sign up here](https://dev.epicgames.com/portal/)
- ✅ **Organization created** in the Developer Portal
- ✅ **Basic understanding** of Epic Online Services concepts

---

## 🚀 Step 1: Create Your Product

### 1.1 Access the Developer Portal

1. Log in to the [Epic Games Developer Portal](https://dev.epicgames.com/portal/)
2. Navigate to **Your Products** in the left sidebar
3. Click **Create Product**

### 1.2 Product Configuration

| Field | Value | Description |
|-------|-------|-------------|
| **Product Name** | `Your Game Name` | Display name for your game |
| **Product Slug** | `your-game-slug` | URL-friendly identifier (lowercase, no spaces) |
| **Product Description** | `Brief description` | Short description of your game |
| **Platform** | `PC` | Primary platform (can add more later) |
| **Engine** | `Custom Engine` | Select "Custom Engine" for Godot |

### 1.3 Product Creation

1. Click **Create Product**
2. Wait for the product to be created (may take a few minutes)
3. Note your **Product ID** - you'll need this in your Godot project

---

## 🔐 Step 2: Set Up Epic Account Services

Epic Account Services enables players to log in using their Epic Games Launcher account.

### 2.1 Enable Epic Account Services

1. In your product dashboard, go to **Product Settings** → **Epic Account Services**
2. Click **Enable Epic Account Services**
3. Configure the following settings:

| Setting | Configuration | Purpose |
|---------|---------------|---------|
| **Display Name** | `Your Game Name` | Name shown during login |
| **Website URL** | `https://yourgame.com` | Your game's website |
| **Privacy Policy URL** | `https://yourgame.com/privacy` | Link to privacy policy |
| **Terms of Service URL** | `https://yourgame.com/terms` | Link to terms of service |

### 2.2 Configure Login Methods

Epic Account Services supports multiple login methods. For GodotEOS, you'll typically use:

- **Epic Games Launcher** - For PC games distributed through Epic
- **Device ID** - For anonymous login (development/testing)
- **Developer Authentication** - For development purposes

### 2.3 Account Linking (Optional)

If your game supports cross-platform play, configure account linking:

1. Go to **Account Linking** section
2. Enable platforms you support (Steam, PlayStation, Xbox, etc.)
3. Configure platform-specific settings

---

## 🔑 Step 3: Set Up Clients and Policies

### 3.1 Create a Client

1. Navigate to **Product Settings** → **Clients**
2. Click **Create Client**
3. Configure client settings:

| Field | Value | Description |
|-------|-------|-------------|
| **Client Name** | `GodotEOS Client` | Descriptive name for your client |
| **Client Type** | `Game` | Select "Game" for your main client |
| **Allowed Platforms** | `Windows` | Platforms this client can access |

### 3.2 Client Credentials

After creating the client, you'll receive:

- **Client ID** - Public identifier (safe to share)
- **Client Secret** - Private key (keep secure!)

⚠️ **Important**: Store your Client Secret securely. You'll need both Client ID and Secret in your Godot project.

### 3.3 Configure Policies

Policies control what permissions your client has:

1. Go to **Policies** tab in your client settings
2. Add the following policies based on your game features:

#### Basic Policies (Required)
```
basic:profile:country:read
basic:profile:displayname:read
basic:profile:language:read
```

#### Achievement Policies
```
achievements:definitions:read
achievements:player:read
achievements:player:write
```

#### Leaderboard Policies
```
leaderboards:definitions:read
leaderboards:scores:read
```

#### Stats Policies
```
stats:definitions:read
stats:player:read
stats:player:write
```

#### Friends Policies
```
friends:list:read
friends:info:read
```

---

## 🎮 Step 4: Set Up Game Services

### 4.1 Enable Required Services

Navigate to **Game Services** in your product dashboard and enable the services you need:

#### Achievements Service
1. Click **Achievements** → **Enable**
2. Configure achievement settings

#### Leaderboards Service
1. Click **Leaderboards** → **Enable**
2. Configure leaderboard settings

#### Stats Service
1. Click **Stats** → **Enable**
2. Configure statistics settings

---

## 🏆 Step 5: Configure Achievements

### 5.1 Create Achievement Definitions

1. Go to **Achievements** → **Definitions**
2. Click **Create Achievement**
3. Configure each achievement:

| Field | Description | Example |
|-------|-------------|---------|
| **API Name** | Internal identifier | `first_kill` |
| **Display Name** | Player-facing name | `First Blood` |
| **Description** | Achievement description | `Get your first kill` |
| **Icon** | Achievement icon | Upload 256x256 PNG |
| **Rarity** | Common/Rare/Epic/Legendary | `Common` |
| **bHidden** | Hide until unlocked | `false` |

### 5.2 Connect Stats to Achievements (Optional)

Some achievements can be automatically unlocked based on stat values:

1. In achievement settings, enable **Stat-based Unlocking**
2. Select the stat that triggers the achievement
3. Set the threshold value

---

## 📊 Step 6: Configure Stats

### 6.1 Create Stat Definitions

Stats track numerical values for players (kills, score, playtime, etc.)

1. Go to **Stats** → **Definitions**
2. Click **Create Stat**
3. Configure stat properties:

| Field | Description | Example |
|-------|-------------|---------|
| **API Name** | Internal identifier | `total_kills` |
| **Display Name** | Player-facing name | `Total Kills` |
| **Type** | `SUM` or `LATEST` | `SUM` (cumulative) |
| **Aggregation** | How stats combine | `SUM` for totals |
| **Default Value** | Starting value | `0` |

### 6.2 Stats vs Achievements Relationship

**Stats** are numerical values that track player progress:
- `total_kills: 150`
- `games_played: 25`
- `high_score: 50000`

**Achievements** are milestones that can be:
- **Manually unlocked** by your game code
- **Automatically unlocked** when stats reach thresholds
- **Hidden or visible** to players

---

## 🏅 Step 7: Configure Leaderboards

### 7.1 Create Leaderboard Definitions

1. Go to **Leaderboards** → **Definitions**
2. Click **Create Leaderboard**
3. Configure leaderboard settings:

| Field | Description | Example |
|-------|-------------|---------|
| **API Name** | Internal identifier | `weekly_high_score` |
| **Display Name** | Player-facing name | `Weekly High Score` |
| **Stat API Name** | Which stat to rank by | `high_score` |
| **Sort Method** | `Descending` (higher is better) | `Descending` |
| **Update Frequency** | How often rankings update | `Daily` |

### 7.2 Leaderboard Types

#### Standard Leaderboards
- Rank players by a single stat
- Update in real-time or on schedule

#### Social Leaderboards
- Show rankings among friends only
- Require friends list permissions

### 7.3 Stats and Leaderboards Connection

Leaderboards automatically rank players based on their stat values:

1. **Stat** `high_score` tracks each player's best score
2. **Leaderboard** ranks players by their `high_score` value
3. Rankings update automatically when stats change

---

## 🔧 Step 8: Configure Deployment

### 8.1 Sandbox vs Live Environment

Epic provides **Sandbox** and **Live** environments:

- **Sandbox**: For development and testing
- **Live**: For production releases

### 8.2 Deployment Settings

1. Go to **Product Settings** → **Deployment**
2. Configure environment-specific settings:

| Setting | Sandbox | Live |
|---------|---------|------|
| **Client Credentials** | Test credentials | Production credentials |
| **Permissions** | Full access | Restricted access |
| **Data** | Test data | Real player data |

### 8.3 Testing in Sandbox

Always test your EOS integration in Sandbox first:

1. Use Sandbox client credentials in your Godot project
2. Create test accounts for development
3. Verify all features work correctly

---

## 📱 Step 9: GodotEOS Integration

### 9.1 Required Configuration

In your Godot project, configure GodotEOS with:

```gdscript
# Initialize EOS with your credentials
var init_result = EOS.initialize({
    "product_name": "Your Game Name",
    "product_version": "1.0.0",
    "product_id": "your-product-id",
    "sandbox_id": "your-sandbox-id",
    "deployment_id": "your-deployment-id",
    "client_id": "your-client-id",
    "client_secret": "your-client-secret"
})
```

### 9.2 Environment-Specific Settings

```gdscript
# Sandbox configuration (development)
const SANDBOX_CONFIG = {
    "client_id": "sandbox-client-id",
    "client_secret": "sandbox-client-secret",
    "sandbox_id": "sandbox-id"
}

# Live configuration (production)
const LIVE_CONFIG = {
    "client_id": "live-client-id",
    "client_secret": "live-client-secret",
    "deployment_id": "live-deployment-id"
}
```

---

## 🧪 Step 10: Testing Your Setup

### 10.1 Test Authentication

1. Implement login flow using Epic Account Services
2. Test different login methods (Launcher, Device ID, Developer)
3. Verify user information retrieval

### 10.2 Test Achievements

1. Create test achievements in Sandbox
2. Implement achievement unlocking in your game
3. Verify achievements appear in the Epic Games Launcher

### 10.3 Test Leaderboards

1. Create test leaderboard in Sandbox
2. Submit scores from your game
3. Verify rankings appear correctly

### 10.4 Test Stats

1. Create test stats in Sandbox
2. Implement stat tracking in your game
3. Verify stat values update correctly

---

## 🚨 Troubleshooting

### Common Issues

#### Authentication Problems
- **Issue**: "Invalid client credentials"
- **Solution**: Verify Client ID and Secret are correct for your environment

#### Achievement Not Unlocking
- **Issue**: Achievement doesn't appear in Launcher
- **Solution**: Check achievement API name matches exactly

#### Leaderboard Not Updating
- **Issue**: Scores not appearing on leaderboard
- **Solution**: Verify stat name matches leaderboard configuration

### Support Resources

- 📚 **EOS Documentation**: [Epic Developer Docs](https://dev.epicgames.com/docs)
- 💬 **Developer Community**: [Epic Forums](https://forums.epicgames.com/)
- 🐛 **Bug Reports**: [Epic Support](https://dev.epicgames.com/support)

---

## 📝 Next Steps

Once your EOS dashboard is configured:

1. ✅ **Implement GodotEOS** in your Godot project
2. ✅ **Test all features** in Sandbox environment
3. ✅ **Deploy to Live** when ready for production
4. ✅ **Monitor player engagement** through EOS analytics

---

## 🔗 Quick Reference

| Service | Dashboard Location | GodotEOS Usage |
|---------|-------------------|----------------|
| **Authentication** | Product Settings → Epic Account Services | `EOS.Auth` |
| **Achievements** | Game Services → Achievements | `EOS.Achievements` |
| **Leaderboards** | Game Services → Leaderboards | `EOS.Leaderboards` |
| **Stats** | Game Services → Stats | `EOS.Achievements` (stats methods) |
| **Friends** | Game Services → Friends | `EOS.Friends` |
| **User Info** | Game Services → User Info | `EOS.UserInfo` |

---

*This guide is specific to GodotEOS integration. For Unreal Engine setup, refer to the [official Epic documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/enable-and-configure-online-services-eos-in-unreal-engine).*