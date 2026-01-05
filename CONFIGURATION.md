# Configuration Guide

This document provides detailed guidance for configuring the munki-ard-csv-enroll script, particularly for complex authentication scenarios.

## Authentication Methods

The script supports multiple authentication methods for accessing munki repositories behind authentication layers. Understanding these options is crucial for successful deployment.

### Overview

| Method | Best For | Security | Silent Deployment |
|--------|----------|----------|-------------------|
| **MDM Profile** | Production environments | High | ✅ Excellent |
| **Hardcoded** | Testing only | Low | ✅ Works |
| **Cloudflare Warp** | Interactive use | High | ❌ Requires user interaction |
| **Cloudflare Tokens** | Production with CF | High | ✅ Excellent |

## Method 1: MDM Profile Authentication (Recommended)

### When to Use
- Production deployments
- Silent installations via MDM
- When credentials need to be managed centrally
- Maximum security requirements

### Configuration
```bash
munki_use_profile_for_AdditionalhttpHeaders=1
munki_profile_identifier="com.oemden.munkiExtraSettings"
```

### How It Works
1. MDM pushes configuration profile containing `AdditionalHttpHeaders`
2. Script extracts authentication headers from the profile
3. Any hardcoded values are reset (security feature)
4. If profile is missing, script fails with clear error message

### Sample MDM Profile Payload
```xml
<key>AdditionalHttpHeaders</key>
<array>
    <string>Authorization: Basic bXVua2k6bXVua2k=</string>
    <string>CF-Access-Client-Id: 1234567890abcd.access</string>
    <string>CF-Access-Client-Secret: 1234567890abcdefghijklmnopqrstuvwxyz</string>
</array>
```

### Benefits
- ✅ Credentials never stored in script
- ✅ Centralized credential management
- ✅ No risk of accidentally committing secrets
- ✅ Profile can be revoked/updated remotely

## Method 2: Hardcoded Authentication (Testing Only)

### When to Use
- Testing and development only
- When MDM profiles are not available
- Temporary setups

### Configuration
```bash
munki_use_profile_for_AdditionalhttpHeaders=0
# Uncomment and set these:
munki_http_basic_auth="Authorization: Basic bXVua2k6bXVua2k="
cf_access_client_id="CF-Access-Client-Id: 1234567890abcd.access"
cf_access_client_secret="CF-Access-Client-Secret: 1234567890abcdefghijklmnopqrstuvwxyz"
```

### Security Considerations
- ⚠️ **Never commit hardcoded credentials to version control**
- ⚠️ **Only use for testing environments**
- ⚠️ **Credentials are visible in process list**

## Cloudflare Zero Trust Integration

### Cloudflare Warp vs Tokens Decision Matrix

| Scenario | Warp | Tokens | Recommendation |
|----------|------|--------|----------------|
| Silent MDM deployment | ❌ User interaction required | ✅ Works | **Use Tokens** |
| Interactive installation | ✅ Works | ✅ Works | Either |
| Automated scripts | ❌ Breaks automation | ✅ Works | **Use Tokens** |
| Maximum security | ✅ Device-based | ✅ Application-based | Depends on policy |

### Cloudflare Warp Setup

Enable when you need device-level authentication and can handle user interaction:

```bash
check_for_cloudflare=1
cf_team_Name="your_team_name"
cf_warp_profile_check=1
cf_warp_profile_identifier="cloudflare_warp"
```

**Requirements:**
- Cloudflare Warp app installed
- Warp profile deployed (usually via MDM)
- User must authenticate to Warp (breaks silent deployment)

**When Warp Checks Run:**
1. Verify Warp app is installed
2. Check team URL accessibility 
3. Verify Warp connection status
4. Validate Warp profile installation (if enabled)

### Cloudflare Tokens (Recommended for CF)

Use for silent deployments with Cloudflare Access:

```bash
check_for_cloudflare=0  # Disable Warp checks
munki_use_profile_for_AdditionalhttpHeaders=1  # Use profile for tokens
```

**Benefits:**
- ✅ No user interaction required
- ✅ Works in silent deployments
- ✅ Application-level authentication
- ✅ Can be managed via MDM profiles

## Security Logic Explanation

### Profile Extraction Priority
When `munki_use_profile_for_AdditionalhttpHeaders=1`:

1. **Profile exists**: Script extracts headers from profile, ignores any hardcoded values
2. **Profile missing**: Script exits with error (fail-fast approach)
3. **Hardcoded values reset**: Any uncommeted hardcoded values are cleared to prevent confusion

This design ensures:
- Clear intent: profile method takes absolute precedence
- No silent fallbacks that could mask configuration issues
- Explicit failure when profile is expected but missing

### Authentication Flow
```mermaid
graph TD
    A[Script starts] --> B{Profile extraction enabled?}
    B -->|No| C[Use hardcoded values]
    B -->|Yes| D{Profile exists?}
    D -->|No| E[Exit with error]
    D -->|Yes| F[Reset hardcoded values]
    F --> G[Extract from profile]
    G --> H[Continue with authentication]
    C --> H
```

## Deployment Scenarios

### Scenario 1: MDM with Cloudflare Access
```bash
# Recommended for production
munki_use_profile_for_AdditionalhttpHeaders=1
munki_profile_identifier="com.oemden.munkiExtraSettings"
check_for_cloudflare=0  # Use tokens, not Warp
```

### Scenario 2: Basic Auth Only
```bash
munki_use_profile_for_AdditionalhttpHeaders=1
munki_profile_identifier="com.oemden.munkiBasicAuth"
check_for_cloudflare=0
```

### Scenario 3: Testing Environment
```bash
munki_use_profile_for_AdditionalhttpHeaders=0
check_for_cloudflare=0
# Uncomment auth variables as needed
```

### Scenario 4: Interactive with Warp
```bash
munki_use_profile_for_AdditionalhttpHeaders=1
check_for_cloudflare=1
cf_warp_profile_check=1
```

## Troubleshooting

### Profile Extraction Issues
**Error**: "Munki profile is NOT installed"
- Verify profile is deployed and installed
- Check profile identifier matches `munki_profile_identifier`
- Use `profiles -P` to list installed profiles

**Error**: "No headers extracted from profile"
- Verify profile contains `AdditionalHttpHeaders` array
- Check header format matches expected strings
- Enable debug mode: `echoDebug=1`

### Cloudflare Issues
**Error**: "Warp Status is Disconnected"
- User needs to authenticate to Warp app
- Consider using tokens instead for silent deployment

**Error**: "Team URL not reachable"
- Check `cf_team_Name` setting
- Verify network connectivity
- May indicate Warp authentication issue

## Best Practices

1. **Always use MDM profiles in production**
2. **Never commit hardcoded credentials**
3. **Use Cloudflare tokens over Warp for automation**
4. **Test authentication method before deployment**
5. **Enable debug mode for troubleshooting: `echoDebug=1`**
6. **Keep profile identifiers consistent across environment**

## Security Recommendations

- Use unique Cloudflare Access applications for enrollment vs runtime
- Rotate access tokens regularly
- Restrict access to enrollment endpoints by source IP if possible
- Monitor access logs for enrollment activity
- Use shortest-lived credentials appropriate for your deployment method