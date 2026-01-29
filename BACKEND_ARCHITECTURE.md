# 🏗️ PYRAMIDMEME EMPIRE - BACKEND ARCHITECTURE

## 📋 SYSTEM OVERVIEW

Complete backend system for managing users, quests, rewards, leaderboards, and admin panel.

---

## 🗄️ DATABASE SCHEMA

### **Technology Stack:**
- **Database**: PostgreSQL (recommended) or MongoDB
- **Hosting**: Supabase / AWS RDS / Railway / Render
- **ORM**: Prisma (for PostgreSQL) or Mongoose (for MongoDB)

---

### **TABLES/COLLECTIONS:**

#### **1. Users**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  wallet_address VARCHAR(42) UNIQUE NOT NULL,
  username VARCHAR(50),
  
  -- Game Stats
  bricks INT DEFAULT 0,
  level INT DEFAULT 1,
  total_taps INT DEFAULT 0,
  pme_balance DECIMAL(18, 6) DEFAULT 0,
  
  -- Premium Status
  is_premium BOOLEAN DEFAULT FALSE,
  has_battle_pass BOOLEAN DEFAULT FALSE,
  premium_expires_at TIMESTAMP,
  battle_pass_expires_at TIMESTAMP,
  
  -- Boosts
  boost_x2_expires_at TIMESTAMP,
  boost_x5_expires_at TIMESTAMP,
  
  -- Energy System
  current_energy INT DEFAULT 100,
  max_energy INT DEFAULT 100,
  last_energy_update TIMESTAMP DEFAULT NOW(),
  
  -- Referrals
  referral_code VARCHAR(20) UNIQUE,
  referred_by VARCHAR(20),
  referral_count INT DEFAULT 0,
  active_referrals INT DEFAULT 0,
  
  -- Timestamps
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  last_login TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_wallet ON users(wallet_address);
CREATE INDEX idx_users_referral ON users(referral_code);
CREATE INDEX idx_users_leaderboard ON users(total_taps DESC, level DESC);
```

#### **2. Quests**
```sql
CREATE TABLE quests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(100) NOT NULL,
  description TEXT,
  quest_type VARCHAR(20) NOT NULL, -- 'social', 'game', 'external'
  icon VARCHAR(10),
  
  -- Requirements
  requirement_type VARCHAR(50), -- 'twitter_follow', 'twitter_like', 'twitter_rt', 'telegram_join', 'tap_count', 'external_api'
  requirement_value TEXT, -- URL, count, API endpoint, etc
  
  -- Rewards
  reward_pme_min DECIMAL(18, 6),
  reward_pme_max DECIMAL(18, 6),
  
  -- Quest Settings
  is_active BOOLEAN DEFAULT TRUE,
  is_daily BOOLEAN DEFAULT TRUE,
  reset_time TIME DEFAULT '00:00:00',
  
  -- Metadata
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  created_by UUID REFERENCES admins(id)
);

CREATE INDEX idx_quests_active ON quests(is_active, is_daily);
```

#### **3. User Quests (Completion Tracking)**
```sql
CREATE TABLE user_quests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  quest_id UUID REFERENCES quests(id) ON DELETE CASCADE,
  
  -- Status
  is_completed BOOLEAN DEFAULT FALSE,
  completed_at TIMESTAMP,
  
  -- Reward
  pme_rewarded DECIMAL(18, 6),
  
  -- Verification (for external APIs)
  verification_data JSONB,
  
  -- Timestamps
  created_at TIMESTAMP DEFAULT NOW(),
  
  UNIQUE(user_id, quest_id, created_at::DATE) -- One completion per user per quest per day
);

CREATE INDEX idx_user_quests_user ON user_quests(user_id);
CREATE INDEX idx_user_quests_status ON user_quests(is_completed, completed_at);
```

#### **4. Transactions (PME Movements)**
```sql
CREATE TABLE transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  
  -- Transaction Details
  type VARCHAR(50) NOT NULL, -- 'tap', 'quest_reward', 'referral_bonus', 'purchase', 'withdrawal'
  amount DECIMAL(18, 6) NOT NULL,
  balance_after DECIMAL(18, 6) NOT NULL,
  
  -- Metadata
  description TEXT,
  metadata JSONB, -- quest_id, referral_id, etc
  
  -- Timestamps
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_transactions_user ON transactions(user_id, created_at DESC);
CREATE INDEX idx_transactions_type ON transactions(type);
```

#### **5. Purchases**
```sql
CREATE TABLE purchases (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  
  -- Purchase Details
  product_type VARCHAR(50) NOT NULL, -- 'premium', 'battle_pass', 'boost_x2', 'boost_x5', 'energy_refill'
  price_usd DECIMAL(10, 2) NOT NULL,
  
  -- Payment Info
  payment_method VARCHAR(50), -- 'usdc', 'stripe', etc
  transaction_hash VARCHAR(100),
  payment_status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'completed', 'failed'
  
  -- Timestamps
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP
);

CREATE INDEX idx_purchases_user ON purchases(user_id);
CREATE INDEX idx_purchases_status ON purchases(payment_status);
```

#### **6. Leaderboard (Materialized View for Performance)**
```sql
CREATE MATERIALIZED VIEW leaderboard AS
SELECT 
  ROW_NUMBER() OVER (ORDER BY total_taps DESC, level DESC) as rank,
  user_id,
  wallet_address,
  username,
  total_taps,
  level,
  pme_balance
FROM users
WHERE total_taps > 0
ORDER BY total_taps DESC, level DESC
LIMIT 1000;

-- Refresh every 5 minutes via cron job
CREATE INDEX idx_leaderboard_rank ON leaderboard(rank);

-- Refresh function (call periodically)
REFRESH MATERIALIZED VIEW CONCURRENTLY leaderboard;
```

#### **7. Admins**
```sql
CREATE TABLE admins (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  wallet_address VARCHAR(42) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE,
  role VARCHAR(20) DEFAULT 'admin', -- 'super_admin', 'admin', 'moderator'
  
  -- Permissions
  can_manage_quests BOOLEAN DEFAULT TRUE,
  can_manage_users BOOLEAN DEFAULT FALSE,
  can_view_analytics BOOLEAN DEFAULT TRUE,
  
  -- Timestamps
  created_at TIMESTAMP DEFAULT NOW(),
  last_login TIMESTAMP
);

CREATE INDEX idx_admins_wallet ON admins(wallet_address);
```

#### **8. Admin Actions Log**
```sql
CREATE TABLE admin_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  admin_id UUID REFERENCES admins(id),
  
  -- Action Details
  action_type VARCHAR(50) NOT NULL, -- 'create_quest', 'update_quest', 'delete_quest', 'ban_user', etc
  target_id UUID, -- quest_id, user_id, etc
  details JSONB,
  
  -- Timestamp
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_admin_logs_admin ON admin_logs(admin_id, created_at DESC);
```

---

## 🔌 API ENDPOINTS

### **Base URL**: `https://api.pyramidmeme.io/v1`

### **Authentication**:
```javascript
// All authenticated endpoints require:
Headers: {
  'Authorization': 'Bearer <JWT_TOKEN>',
  'Content-Type': 'application/json'
}
```

---

### **USER ENDPOINTS**

#### **POST /auth/connect**
Connect wallet and get JWT token
```json
Request:
{
  "wallet_address": "0x123...",
  "signature": "0xabc...", // Signed message for verification
  "referral_code": "ABC123" // Optional
}

Response:
{
  "token": "eyJhbGc...",
  "user": {
    "id": "uuid",
    "wallet_address": "0x123...",
    "bricks": 0,
    "level": 1,
    "pme_balance": "0.000000",
    "is_premium": false,
    "referral_code": "XYZ789"
  }
}
```

#### **GET /users/me**
Get current user data
```json
Response:
{
  "id": "uuid",
  "wallet_address": "0x123...",
  "bricks": 28,
  "level": 1,
  "total_taps": 28,
  "pme_balance": "45.250000",
  "current_energy": 72,
  "max_energy": 100,
  "is_premium": false,
  "has_battle_pass": false,
  "referral_code": "ABC123",
  "referral_count": 3,
  "active_referrals": 1
}
```

#### **POST /users/tap**
Record a tap
```json
Request:
{
  "timestamp": 1234567890
}

Response:
{
  "bricks": 29,
  "level": 1,
  "pme_earned": "2.500000", // Hidden amount (TBA in frontend)
  "current_energy": 71,
  "cooldown_remaining": 0
}
```

#### **GET /users/leaderboard**
Get leaderboard
```json
Query params: ?limit=10&offset=0

Response:
{
  "leaderboard": [
    {
      "rank": 1,
      "username": "CryptoKing",
      "total_taps": 8934,
      "level": 89,
      "winnings": "23W" // Weekly $PME earned
    },
    // ... more players
  ],
  "user_rank": {
    "rank": 47,
    "total_taps": 28,
    "level": 1
  }
}
```

---

### **QUEST ENDPOINTS**

#### **GET /quests**
Get available quests
```json
Response:
{
  "quests": [
    {
      "id": "uuid",
      "title": "Follow on X",
      "description": "Follow @PyramidMeme on X",
      "icon": "🐦",
      "type": "social",
      "reward": "TBA",
      "is_completed": false,
      "requirement": {
        "type": "twitter_follow",
        "url": "https://x.com/pyramidmeme"
      }
    },
    // ... more quests
  ]
}
```

#### **POST /quests/:id/complete**
Mark quest as completed (triggers verification)
```json
Request:
{
  "quest_id": "uuid",
  "verification_data": {} // For external APIs
}

Response:
{
  "success": true,
  "pme_rewarded": "25.500000",
  "message": "Quest completed! You earned 25.50 $PME!"
}
```

---

### **PURCHASE ENDPOINTS**

#### **POST /purchases/initiate**
Start a purchase
```json
Request:
{
  "product_type": "premium", // or "battle_pass", "boost_x2", "boost_x5", "energy_refill"
  "payment_method": "usdc"
}

Response:
{
  "purchase_id": "uuid",
  "amount_usd": 2.00,
  "amount_usdc": "2000000", // 2 USDC (6 decimals)
  "recipient_address": "0xRecipientWallet...",
  "expiry": 1234567890
}
```

#### **POST /purchases/:id/confirm**
Confirm payment (after blockchain transaction)
```json
Request:
{
  "transaction_hash": "0xTransactionHash..."
}

Response:
{
  "success": true,
  "product_activated": true,
  "expires_at": "2024-02-26T00:00:00Z" // For time-limited products
}
```

---

### **ADMIN ENDPOINTS**

#### **POST /admin/auth**
Admin login
```json
Request:
{
  "wallet_address": "0xAdmin...",
  "signature": "0xSignature..."
}

Response:
{
  "token": "eyJhbGc...",
  "role": "super_admin",
  "permissions": {
    "can_manage_quests": true,
    "can_manage_users": true,
    "can_view_analytics": true
  }
}
```

#### **GET /admin/quests**
List all quests (admin view)
```json
Response:
{
  "quests": [
    {
      "id": "uuid",
      "title": "Follow on X",
      "type": "social",
      "is_active": true,
      "is_daily": true,
      "reward_range": "10-50 $PME",
      "completions_today": 234,
      "created_at": "2024-01-01T00:00:00Z"
    },
    // ... more quests
  ]
}
```

#### **POST /admin/quests**
Create new quest
```json
Request:
{
  "title": "Join Telegram",
  "description": "Join our community",
  "type": "social",
  "icon": "💬",
  "requirement_type": "telegram_join",
  "requirement_value": "https://t.me/pyramidmeme",
  "reward_pme_min": 10,
  "reward_pme_max": 30,
  "is_active": true,
  "is_daily": true
}

Response:
{
  "quest_id": "uuid",
  "success": true
}
```

#### **PUT /admin/quests/:id**
Update quest
```json
Request:
{
  "title": "Updated Title",
  "is_active": false,
  "reward_pme_max": 50
}

Response:
{
  "success": true
}
```

#### **DELETE /admin/quests/:id**
Delete quest
```json
Response:
{
  "success": true
}
```

#### **GET /admin/analytics**
Get system analytics
```json
Response:
{
  "total_users": 12456,
  "active_users_today": 3421,
  "total_taps_today": 89234,
  "total_pme_distributed": "125678.45",
  "premium_users": 234,
  "battle_pass_users": 156,
  "revenue_today": 456.78,
  "top_quest_completions": [
    {
      "quest_title": "Follow on X",
      "completions": 1234
    }
  ]
}
```

#### **GET /admin/users**
List users with filters
```json
Query params: ?search=0x123&limit=50&offset=0

Response:
{
  "users": [
    {
      "id": "uuid",
      "wallet_address": "0x123...",
      "bricks": 1234,
      "level": 12,
      "pme_balance": "567.89",
      "is_premium": true,
      "created_at": "2024-01-15T00:00:00Z"
    },
    // ... more users
  ],
  "total": 12456
}
```

---

## 🔐 SECURITY CONSIDERATIONS

### **Authentication**:
- Use JWT tokens with 24h expiry
- Wallet signature verification for login
- Refresh tokens for long sessions

### **Rate Limiting**:
```javascript
// Per IP/Wallet limits:
/users/tap: 1 request per 2 seconds (free), unlimited (premium)
/quests/:id/complete: 10 per hour
/admin/*: 100 per minute
```

### **Quest Verification**:
```javascript
// Social quests verification methods:
1. Twitter Follow: Use Twitter API to check follow status
2. Twitter Like/RT: Check engagement via Twitter API
3. Telegram Join: Verify via Telegram Bot API
4. External API: Call external endpoint with user data
```

### **Payment Security**:
- Verify blockchain transactions before activation
- Check USDC contract address on Base Network
- Store transaction hashes for audit trail
- Implement timeout for pending payments (15 min)

---

## 🚀 DEPLOYMENT STACK

### **Recommended Setup**:

#### **Backend API**:
- **Framework**: Node.js + Express or NestJS
- **Hosting**: Railway / Render / DigitalOcean / AWS
- **Environment**: Docker container

#### **Database**:
- **Provider**: Supabase (PostgreSQL) or MongoDB Atlas
- **Backups**: Daily automated backups
- **Replication**: Master-slave for read-heavy operations

#### **Cache Layer**:
- **Redis**: For leaderboard caching, session storage
- **TTL**: 5 minutes for leaderboard, 1 hour for user stats

#### **Background Jobs**:
- **Queue**: Bull (Redis-based) or AWS SQS
- **Jobs**:
  - Energy regeneration (every 30s)
  - Leaderboard refresh (every 5 min)
  - Quest reset (daily at 00:00 UTC)
  - Premium/Battle Pass expiry check (hourly)

#### **Monitoring**:
- **APM**: Datadog / New Relic / Sentry
- **Logging**: Winston + CloudWatch / Logtail
- **Alerts**: PagerDuty for critical failures

---

## 📊 ADMIN PANEL FRONTEND

### **Tech Stack**:
- **Framework**: Next.js + React
- **UI**: Tailwind CSS + shadcn/ui
- **Charts**: Recharts or Chart.js
- **Auth**: Wallet connect (MetaMask)

### **Pages**:

1. **Dashboard** (`/admin`)
   - Total users, active users today
   - Total taps, $PME distributed
   - Revenue metrics
   - Quick actions

2. **Quests Management** (`/admin/quests`)
   - List all quests
   - Create/Edit/Delete quests
   - View completion stats
   - Toggle active status

3. **Users** (`/admin/users`)
   - Search users by wallet
   - View user details
   - Ban/unban users
   - Adjust balances (with log)

4. **Analytics** (`/admin/analytics`)
   - User growth chart
   - Taps over time
   - Revenue breakdown
   - Quest performance

5. **Transactions** (`/admin/transactions`)
   - All $PME movements
   - Filter by type, user, date
   - Export to CSV

6. **Settings** (`/admin/settings`)
   - Quest templates
   - Reward ranges
   - System config

---

## 💾 EXAMPLE BACKEND CODE

### **Energy Regeneration (Background Job)**:
```javascript
// jobs/energyRegen.js
import cron from 'node-cron';
import { db } from '../database';

// Run every 30 seconds
cron.schedule('*/30 * * * * *', async () => {
  try {
    // Update energy for all free users
    await db.query(`
      UPDATE users
      SET 
        current_energy = LEAST(current_energy + 1, max_energy),
        last_energy_update = NOW()
      WHERE 
        is_premium = FALSE 
        AND has_battle_pass = FALSE
        AND current_energy < max_energy
    `);
  } catch (error) {
    console.error('Energy regen error:', error);
  }
});
```

### **Tap Endpoint**:
```javascript
// routes/users.js
router.post('/tap', authenticateUser, async (req, res) => {
  const user = req.user;
  const now = Date.now();
  
  // Check cooldown (free users only)
  if (!user.is_premium && !user.has_battle_pass) {
    const timeSinceLastTap = now - user.last_tap_time;
    if (timeSinceLastTap < 2000) {
      return res.status(429).json({ error: 'Cooldown active' });
    }
    
    // Check energy
    if (user.current_energy <= 0) {
      return res.status(429).json({ error: 'No energy' });
    }
  }
  
  // Calculate $PME reward (random 1-3, hidden from user)
  const pmeGain = Math.floor(Math.random() * 3) + 1;
  
  // Update user
  const result = await db.query(`
    UPDATE users
    SET 
      bricks = bricks + 1,
      total_taps = total_taps + 1,
      pme_balance = pme_balance + $1,
      current_energy = CASE 
        WHEN is_premium OR has_battle_pass THEN current_energy
        ELSE GREATEST(current_energy - 1, 0)
      END,
      level = FLOOR(bricks / 100) + 1,
      last_tap_time = $2
    WHERE id = $3
    RETURNING bricks, level, pme_balance, current_energy
  `, [pmeGain, now, user.id]);
  
  // Log transaction
  await db.query(`
    INSERT INTO transactions (user_id, type, amount, balance_after, description)
    VALUES ($1, 'tap', $2, $3, 'Tap reward')
  `, [user.id, pmeGain, result.rows[0].pme_balance]);
  
  res.json({
    bricks: result.rows[0].bricks,
    level: result.rows[0].level,
    pme_earned: pmeGain.toString(),
    current_energy: result.rows[0].current_energy
  });
});
```

---

## 🎯 NEXT STEPS

### **Phase 1: Backend Setup (Week 1-2)**
1. Set up PostgreSQL database on Supabase
2. Create all tables with indexes
3. Build authentication system
4. Implement core API endpoints (tap, quests, leaderboard)

### **Phase 2: Admin Panel (Week 3)**
1. Create Next.js admin panel
2. Build Quest management UI
3. Implement analytics dashboard
4. Add user management features

### **Phase 3: Integration (Week 4)**
1. Connect frontend V5 to backend API
2. Test all flows end-to-end
3. Deploy to production
4. Monitor and optimize

---

## 📝 ENVIRONMENT VARIABLES

```env
# Database
DATABASE_URL=postgresql://user:pass@host:5432/pyramidmeme
REDIS_URL=redis://host:6379

# JWT
JWT_SECRET=your-super-secret-key-here
JWT_EXPIRES_IN=24h

# Blockchain
BASE_RPC_URL=https://mainnet.base.org
USDC_CONTRACT_ADDRESS=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913
PAYMENT_WALLET_ADDRESS=0xYourPaymentWallet...

# APIs
TWITTER_API_KEY=your-twitter-api-key
TWITTER_API_SECRET=your-twitter-api-secret
TELEGRAM_BOT_TOKEN=your-telegram-bot-token

# Admin
SUPER_ADMIN_WALLET=0xYourAdminWallet...

# Monitoring
SENTRY_DSN=your-sentry-dsn
```

---

**This architecture is production-ready and scalable to millions of users!** 🚀
