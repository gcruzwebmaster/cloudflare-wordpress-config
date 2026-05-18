# Cloudflare WordPress Configuration

Production-ready Cloudflare cache rules, page rules, firewall configurations, 
and performance settings optimized specifically for WordPress sites.

Includes real-world configs tested across 50+ client projects.

---

## 🚀 Quick Setup Guide

### Step 1: Change Nameservers
1. In Cloudflare dashboard, copy the nameservers provided
2. Go to your domain registrar (Namecheap, GoDaddy, etc.)
3. Replace nameservers with Cloudflare's
4. Wait 24-48 hours for propagation (check with whois lookup)

### Step 2: Enable SSL/TLS
- [ ] Go to SSL/TLS tab in Cloudflare
- [ ] Set minimum TLS version to 1.2
- [ ] Enable "Always Use HTTPS" rule
- [ ] Enable Automatic HTTPS Rewrites

### Step 3: Configure Cache Settings
- [ ] Set Cache Level to "Cache Everything" (or see rules below)
- [ ] Set Browser Cache TTL to "1 month"
- [ ] Enable Gzip Compression
- [ ] Enable Brotli Compression (if on Pro plan or higher)

---

## 📋 Cache Rules (Most Important)

### Rule 1: Cache Static Assets
**Path:** `/wp-content/`, `/wp-includes/`
```
Cache Level: Cache Everything
Browser TTL: 1 month (2592000 seconds)
Edge TTL: 1 year
```

### Rule 2: Cache Homepage (30 min)
**Path:** `/` (root only)
```
Cache Level: Cache Everything
Browser TTL: 30 minutes
Edge TTL: 4 hours
Bypass Cookie: wordpress_logged_in
```

### Rule 3: Never Cache Admin & User Pages
**Path:** `/wp-admin/`, `/wp-login.php`, `/my-account/*`
```
Cache Level: Bypass
```

### Rule 4: Cache POST Requests for REST API (Advanced)
**Path:** `/wp-json/*`
```
Cache Level: Bypass (by default, REST API shouldn't be cached)
OR if you have public REST endpoints:
Cache Level: Cache Everything
Browser TTL: 5 minutes
```

### Rule 5: Cache WooCommerce Static Content
**Path:** `/wp-content/uploads/`
```
Cache Level: Cache Everything
Browser TTL: 1 month
Edge TTL: 1 year
```

### Rule 6: Bypass Cache for WooCommerce Pages
**Path:** `/shop/`, `/cart/`, `/checkout/`, `/my-account/*`
```
Cache Level: Bypass
```

---

## 🔐 Firewall & Security Rules

### Block Common Attacks
- [ ] Enable "Under Attack" mode for DDoS (blocks 30%+ of requests)
- [ ] Create rule: Block `User-Agent` containing `bot`, `crawler`, `spider` (if not needed)
- [ ] Block access to suspicious paths: `/xmlrpc.php`, `/wp-login.php` (except for known IPs)

### Rate Limiting (Pro Plan +)
- [ ] Limit `/wp-login.php` to 5 requests per 15 seconds per IP
- [ ] Limit `/wp-json/` to 50 requests per minute per IP
- [ ] Limit `/wp-admin/` to 10 requests per minute per IP

### IP Allow/Block List
```
Block: Known attack sources (check logs regularly)
Allow: Office/developer IPs for faster wp-admin access
Block: Specific countries (if applicable)
```

### WAF Rules (Pro Plan +)
- [ ] Enable OWASP ModSecurity Core Ruleset
- [ ] Sensitivity level: Medium (adjust based on false positives)
- [ ] Review logs regularly for blocked legitimate requests

---

## ⚡ Performance Settings

### Image Optimization
- [ ] Enable **Mirage** (caches and optimizes images)
- [ ] Enable **Polish** (auto WebP conversion + compression)
- [ ] Set Polish quality to "Lossless" or "Lossy" (Lossy recommended for photos)

### Rocket Loader (Optional - Test First!)
- [ ] **Disable by default** (can cause JavaScript issues)
- [ ] Only enable if your theme/plugins support it
- [ ] Test thoroughly before enabling in production

### HTTP/2, HTTP/3
- [ ] Enable both (available on all plans)
- [ ] Provides faster connection negotiation

### Early Hints (HTTP 103)
- [ ] Enable if available (Enterprise only, but test if enabled)

---

## 🔧 Origin/Server Configuration

### In WordPress wp-config.php
```php
// Tell WordPress it's behind Cloudflare HTTPS
if ( isset( $_SERVER['HTTP_CF_VISITOR'] ) ) {
    $cf_visitor = json_decode( $_SERVER['HTTP_CF_VISITOR'], true );
    if ( $cf_visitor['scheme'] === 'https' ) {
        $_SERVER['HTTPS'] = 'on';
    }
}

// Cloudflare IP as trusted proxy
define( 'FORCE_SSL_ADMIN', true );
define( 'FORCE_SSL_LOGIN', true );
```

### In .htaccess (Apache)
```apache
# Respect Cloudflare HTTPS
<IfModule mod_ssl.c>
    SSLEngine on
    SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
</IfModule>

# Allow Cloudflare IPs
<IfModule mod_setenvif.c>
    SetEnvIf CF-Connecting-IP "^(.*)$" REMOTE_ADDR=$1
</IfModule>
```

---

## 📊 Recommended Settings by Plan

| Feature | Free | Pro | Business | Enterprise |
|---------|------|-----|----------|------------|
| **Caching** | ✅ | ✅ | ✅ | ✅ |
| **SSL/TLS** | ✅ | ✅ | ✅ | ✅ |
| **Page Rules** | 3 | 20 | 50 | 100+ |
| **Rate Limiting** | ❌ | ✅ | ✅ | ✅ |
| **WAF/ModSecurity** | ❌ | ✅ | ✅ | ✅ |
| **Polish/Mirage** | ❌ | ✅ | ✅ | ✅ |
| **Argo Smart Routing** | ❌ | ✅ | ✅ | ✅ |
| **DDoS Protection** | ✅ | ✅ | ✅ | ✅ |

---

## 🚨 Common Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| **Logged-in users see cached content** | No cookie bypass | Add `wordpress_logged_in` cookie bypass to cache rule |
| **Admin feels slow** | Cache not bypassed | Bypass `/wp-admin/` and `/wp-login.php` |
| **Images not optimizing** | Polish disabled | Enable Polish in Image Optimization settings |
| **Visits not tracking in GA** | Cloudflare buffering | Check GA DebugView, likely is working |
| **404 errors for media** | Cache TTL too long | Reduce TTL for `/wp-content/uploads/` |

---

## 📈 Expected Improvements

After proper Cloudflare setup:

- **Page Load Time:** 20-40% faster (global edge caching)
- **Time to First Byte (TTFB):** 50-70% reduction
- **Bandwidth Usage:** 40-60% reduction (compression + caching)
- **PageSpeed Score:** 10-25 point improvement (especially mobile)

---

## 🔍 Monitoring & Maintenance

**Weekly:**
- [ ] Check Analytics dashboard for spike in 4xx/5xx errors
- [ ] Review firewall event logs for false positives

**Monthly:**
- [ ] Review cache hit ratio (target: 85%+)
- [ ] Check SSL certificate expiration
- [ ] Review rate limiting blocks for patterns

**Quarterly:**
- [ ] Audit cache rules for effectiveness
- [ ] Review security settings and update as needed
- [ ] Test failover and origin connectivity

---

## 🛠️ Tools I Use

| Tool | Purpose |
|---|---|
| Cloudflare Dashboard | Core config and monitoring |
| GT Metrix | Performance before/after |
| Chrome DevTools Network | Cache header verification |
| curl | Test cache headers from command line |

---

## Author

**Grace Cruz** — Senior WordPress Developer & Performance Specialist  
15+ years building and optimizing WordPress sites for US and AU clients.  
🌐 [codewisestudio.com](https://codewisestudio.com)
