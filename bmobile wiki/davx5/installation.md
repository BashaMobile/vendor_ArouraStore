# DAVx⁵ Installation Guide

## Pre-installed (bmobile ROM)

If you're using the bmobile LineageOS ROM, DAVx⁵ is already pre-installed as a system app. No additional installation is required.

## Manual Installation

If you need to install DAVx⁵ manually:

### From APK
1. Download the latest DAVx⁵ APK from [F-Droid](https://f-droid.org/packages/at.bitfire.davdroid/) or [GitHub](https://github.com/bitfireAT/davx5/releases)
2. Enable "Unknown Sources" in Android Settings > Security
3. Install the APK file

### From F-Droid
1. Install F-Droid from [f-droid.org](https://f-droid.org/)
2. Search for "DAVx⁵" (or "DAVdroid") in F-Droid
3. Install the app

### From Google Play Store
1. Search for "DAVx⁵" in Google Play Store
2. Install the app (paid version available)

## First Time Setup

### 1. Grant Permissions
When you first open DAVx⁵, grant the following permissions:
- Contacts (for contact synchronization)
- Calendar (for calendar synchronization)
- Storage (for debugging logs, optional)

### 2. Account Setup
DAVx⁵ requires a compatible server. You can use:
- **Self-hosted servers**: Nextcloud, ownCloud
- **Cloud services**: iCloud, Google, Fastmail
- **Test servers**: For testing purposes

### 3. Create Your First Account

#### For Nextcloud/ownCloud:
1. Open DAVx⁵
2. Tap "+" to add account
3. Choose "Login with URL and username"
4. Enter your server URL (e.g., `https://cloud.example.com`)
5. Enter username and password
6. Select what to sync (Calendars, Contacts, Tasks)

#### For iCloud:
1. Open DAVx⁵
2. Tap "+" to add account
3. Choose "Login with Apple ID"
4. Enter your Apple ID credentials
5. Grant permissions on iCloud website
6. Select what to sync

#### For Google:
1. Open DAVx⁵
2. Tap "+" to add account
3. Choose "Login with Google"
4. Enter Google credentials
5. Grant permissions
6. Select what to sync

## Server Compatibility

### Supported Servers
- **Nextcloud**: Full support for all features
- **ownCloud**: Full support
- **Baïkal**: CalDAV/CardDAV server
- **Radicale**: Lightweight CalDAV/CardDAV server
- **iCloud**: Apple iCloud service
- **Google**: Google Calendar/Contacts
- **Fastmail**: Email provider with CalDAV/CardDAV
- **Zoho**: Business email/calendar service

### Server Requirements
- CalDAV/CardDAV protocol support
- HTTPS encryption (recommended)
- Proper authentication methods
- Valid SSL certificates

## Advanced Setup Options

### Custom Server Configuration
For custom or enterprise servers:
1. Choose "Login with URL and username"
2. Enter full server URL
3. Configure authentication type
4. Set custom ports if needed
5. Configure proxy settings

### Certificate Handling
- DAVx⁵ validates SSL certificates by default
- For self-signed certificates: Accept in app or install CA certificate
- For enterprise certificates: Install company CA certificate

## Post-Installation Configuration

### Sync Intervals
1. Go to Account Settings
2. Set sync intervals (15min to Manual)
3. Configure WiFi-only sync
4. Set battery optimization exceptions

### Notification Settings
1. Enable/disable sync notifications
2. Configure notification types
3. Set quiet hours
4. Customize notification sounds

## Troubleshooting Installation

### Connection Issues
**Problem**: Cannot connect to server
**Solutions**:
1. Verify server URL (include https://)
2. Check username/password
3. Test server connectivity with browser
4. Check firewall/proxy settings
5. Verify SSL certificate validity

### Authentication Failures
**Problem**: Login credentials rejected
**Solutions**:
1. Verify username/password
2. Check if two-factor authentication is enabled
3. Try app-specific passwords (for Google/iCloud)
4. Check server account permissions

### Permission Issues
**Problem**: Cannot access contacts/calendar
**Solutions**:
1. Grant permissions in Android Settings
2. Check account permissions on server
3. Verify DAVx⁵ has necessary Android permissions
4. Try clearing app data and reconfiguring

### SSL Certificate Errors
**Problem**: SSL certificate validation fails
**Solutions**:
1. Check certificate expiry date
2. Verify certificate issuer
3. For self-signed: Accept certificate in DAVx⁵
4. Install proper CA certificate

## Testing Setup

### Test Synchronization
1. Create a test calendar/contact on server
2. Force sync in DAVx⁵
3. Verify data appears in Android apps
4. Test creating items in Android apps
5. Verify sync back to server

### Debug Logging
1. Enable debug logging in DAVx⁵ settings
2. Perform sync operation
3. Export logs for analysis
4. Check logs for error messages

## Next Steps

Once installed and configured, proceed to:
- [Usage Guide](usage.md) - Learn how to use DAVx⁵ effectively
- [Configuration Guide](configuration.md) - Advanced configuration options
- [Integration Guide](integration.md) - Integrate with Android apps