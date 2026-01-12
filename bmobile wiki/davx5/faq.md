# DAVx⁵ FAQ

## General Questions

### What is DAVx⁵?
DAVx⁵ is a CalDAV/CardDAV client for Android that synchronizes calendars, contacts, and tasks with various servers including Nextcloud, ownCloud, iCloud, Google, and others.

### What are CalDAV and CardDAV?
- **CalDAV**: Protocol for synchronizing calendars and events
- **CardDAV**: Protocol for synchronizing contacts and address books
- DAVx⁵ acts as a bridge between Android and these server protocols

### Is DAVx⁵ free?
DAVx⁵ is free and open source. A paid version is available on Google Play Store with additional features.

### Does DAVx⁵ work offline?
Yes, DAVx⁵ syncs data locally to your device, allowing full offline access. Changes sync when online.

## Installation and Setup

### How do I install DAVx⁵?
- Download from F-Droid (recommended) or Google Play Store
- Enable "Install unknown apps" if using APK
- Install and grant required permissions
- For bmobile ROM users: DAVx⁵ is pre-installed

### What permissions does DAVx⁵ need?
- **Contacts**: To sync contact data
- **Calendar**: To sync calendar events
- **Storage**: For debug logs (optional)

### Why do I need a server?
DAVx⁵ requires a CalDAV/CardDAV compatible server to store and sync your data across devices.

## Server Setup

### Which servers are supported?
- **Nextcloud** (recommended)
- **ownCloud**
- **Baïkal**
- **Radicale**
- **iCloud**
- **Google**
- **Fastmail**
- **Zoho**
- Any CalDAV/CardDAV compliant server

### How do I set up Nextcloud?
1. Install Nextcloud server
2. Enable CalDAV/CardDAV apps
3. Create user account
4. Use server URL, username, and password in DAVx⁵

### Can I use free services?
- iCloud (with app-specific password)
- Google (with app password)
- Fastmail (paid service)
- Some providers offer limited free CalDAV/CardDAV

### What about self-hosting?
Self-hosting gives you full control:
- Nextcloud is easiest to set up
- Baïkal is lightweight and CalDAV/CardDAV focused
- Many tutorials available online

## Synchronization

### How often does sync happen?
- Configurable from 15 minutes to manual
- Push notifications (real-time) for some servers
- Background sync based on Android settings

### What data gets synchronized?
- **Calendars**: Events, reminders, recurring events
- **Contacts**: Names, phone numbers, emails, addresses
- **Tasks**: To-do items, due dates, priorities

### Can I sync multiple accounts?
Yes, DAVx⁵ supports multiple CalDAV/CardDAV accounts from different providers.

### Does sync work both ways?
Yes, changes made on Android sync to server, and server changes sync to Android.

## Android Integration

### Which Android apps work with DAVx⁵?
- **Calendar**: Google Calendar, Simple Calendar, etc.
- **Contacts**: Google Contacts, Simple Contacts, etc.
- **Tasks**: Tasks.org, OpenTasks, etc.

### Why don't I see my calendars/contacts?
- Ensure DAVx⁵ account is active in Android settings
- Force sync in DAVx⁵
- Check Android account sync settings
- Restart calendar/contacts apps

### Can I use Google Calendar/Contacts?
Yes, but you'll need to set up DAVx⁵ separately. Google services work alongside DAVx⁵.

## Privacy and Security

### Is my data secure?
- Data is encrypted in transit (HTTPS)
- Server-side encryption available on some servers
- DAVx⁵ doesn't store your data permanently
- No data collection by DAVx⁵

### Does DAVx⁵ send data to third parties?
No, DAVx⁵ only communicates with your configured server. No analytics or tracking.

### What about iCloud/Google passwords?
- Use app-specific passwords for better security
- DAVx⁵ stores credentials securely using Android Keystore
- Credentials are encrypted on device

## Troubleshooting

### Sync not working
- Check internet connection
- Verify server URL and credentials
- Force manual sync
- Check debug logs

### Authentication failed
- Verify username/password
- Check if two-factor authentication is enabled
- Try app-specific passwords
- Reset password if necessary

### SSL certificate errors
- Check certificate validity
- Accept self-signed certificates in DAVx⁵
- Install CA certificate for custom servers
- Update device certificates

### Slow synchronization
- Check internet speed
- Reduce sync frequency
- Sync fewer calendars/address books
- Use WiFi instead of mobile data

## Advanced Features

### What is push synchronization?
Push sync provides real-time updates without polling the server. Supported by some servers (Nextcloud, etc.).

### Can I sync tasks?
Yes, DAVx⁵ supports VTODO (task) synchronization with compatible servers and apps.

### What about attachments?
Calendar attachments are supported if your server allows them. Contact photos sync automatically.

### Can I share calendars?
Sharing depends on server capabilities. Most servers support calendar sharing through their web interface.

## Performance and Battery

### Does DAVx⁵ drain battery?
Minimal impact with proper settings:
- Use longer sync intervals
- Enable WiFi-only sync
- Disable battery optimization for DAVx⁵
- Use push sync if available

### How much data does it use?
Depends on data size and sync frequency:
- Typical: 10-50MB per month for average user
- Enable WiFi-only to reduce mobile data usage
- Monitor in Android data usage settings

### Can I reduce sync frequency?
Yes, adjust sync intervals in account settings. Less frequent sync saves battery and data.

## Data Management

### How do I backup my data?
- Server-side backups (recommended)
- Export calendars as ICS files
- Export contacts as VCF files
- Android backup includes local data

### What happens if I delete an account?
Local data may be kept or deleted based on your settings. Server data remains untouched.

### Can I migrate between servers?
- Export data from old server
- Import to new server
- Reconfigure DAVx⁵ with new server
- Sync will download data to device

## Compatibility

### Which Android versions?
DAVx⁵ requires Android 5.0 (API 21) or higher.

### Does it work without Google services?
Yes, DAVx⁵ works independently of Google Play Services.

### Can I use it on tablets?
Yes, DAVx⁵ works on all Android devices including tablets and foldables.

## Development and Support

### Is DAVx⁵ open source?
Yes, fully open source under GPLv3 license.

### How do I report bugs?
- Create issue on GitHub with debug logs
- Include Android version, DAVx⁵ version, server type
- Provide steps to reproduce

### Can I contribute?
Yes, contributions welcome. Check GitHub for contribution guidelines.

### Where to get help?
- DAVx⁵ documentation
- F-Droid forum
- GitHub issues
- Community forums

## Tips and Best Practices

### Server selection
- Nextcloud for full-featured self-hosting
- iCloud for Apple ecosystem integration
- Fastmail for reliable hosted service

### Account management
- Use app-specific passwords when possible
- Regularly update passwords
- Monitor account access

### Performance optimization
- Use push sync when available
- Set appropriate sync intervals
- Keep app updated
- Monitor battery and data usage

### Data organization
- Create separate calendars for different purposes
- Use contact groups for organization
- Archive completed tasks regularly

### Backup strategy
- Regular server backups
- Export important data periodically
- Test restore procedures
- Keep multiple backup copies