# DAVx⁵ Troubleshooting Guide

## Installation and Setup Issues

### App Won't Install
**Symptoms**: Installation fails or app won't open

**Solutions**:
1. **Check Android Version**
   - DAVx⁵ requires Android 5.0+
   - Update Android if possible
   - Check device compatibility

2. **Enable Unknown Sources**
   - Settings > Security > Install unknown apps
   - Enable for your browser/file manager
   - Try installation again

3. **Clear Package Installer Data**
   - Settings > Apps > Package Installer
   - Clear cache and storage
   - Restart device and reinstall

### Permission Issues on Startup
**Symptoms**: App requests permissions repeatedly

**Solutions**:
1. **Grant All Permissions**
   - Contacts permission for contact sync
   - Calendar permission for calendar sync
   - Storage permission for logs/debugging

2. **Check Permission Settings**
   - Settings > Apps > DAVx⁵ > Permissions
   - Enable all required permissions
   - Restart app

## Account Setup Problems

### Cannot Connect to Server
**Symptoms**: "Connection failed" or authentication errors

**Common Issues**:
1. **Wrong Server URL**
   - Include https:// prefix
   - Check for trailing slashes
   - Verify server domain spelling

2. **Network Issues**
   - Check internet connection
   - Try different network (WiFi/mobile)
   - Disable VPN temporarily

3. **SSL Certificate Problems**
   - Accept self-signed certificates in app
   - Install CA certificate if self-signed
   - Check certificate expiry

### Authentication Failures
**Symptoms**: Invalid credentials or login failed

**Solutions**:
1. **Verify Credentials**
   - Check username/password
   - Try app-specific passwords (Google/iCloud)
   - Reset password if necessary

2. **Two-Factor Authentication**
   - Generate app-specific password
   - Use authenticator app codes
   - Check account security settings

3. **Account Permissions**
   - Verify CalDAV/CardDAV access
   - Check server account permissions
   - Contact server administrator

### Server Compatibility Issues
**Symptoms**: Server not recognized or features missing

**Solutions**:
1. **Check Server Type**
   - Confirm CalDAV/CardDAV support
   - Verify protocol versions
   - Check server software compatibility

2. **Server Configuration**
   - Enable CalDAV/CardDAV in server settings
   - Check firewall/proxy settings
   - Verify server URLs and ports

## Synchronization Problems

### Sync Never Completes
**Symptoms**: Sync progress stuck or times out

**Solutions**:
1. **Check Network Connection**
   - Stable internet required
   - Try different network
   - Check bandwidth limitations

2. **Server Load**
   - Server may be overloaded
   - Try during off-peak hours
   - Contact server administrator

3. **Large Data Sets**
   - Reduce sync scope temporarily
   - Sync fewer calendars/address books
   - Archive old data

### Sync Errors and Conflicts

#### 403 Forbidden
- Check account permissions
- Verify server access rights
- Contact server admin

#### 404 Not Found
- Check collection URLs
- Verify calendar/address book exists
- Recreate missing collections

#### 409 Conflict
- Resolve data conflicts manually
- Check conflict resolution settings
- Clean up duplicate entries

#### 500 Server Error
- Server software issue
- Contact server administrator
- Check server logs

### Data Not Appearing
**Symptoms**: Calendars/contacts don't show in Android apps

**Solutions**:
1. **Check Sync Status**
   - Force manual sync
   - Check sync status in DAVx⁵
   - Review error messages

2. **Android Account Settings**
   - Verify DAVx⁵ account active
   - Check Android account sync settings
   - Restart Android calendar/contacts apps

3. **App Compatibility**
   - Test with different calendar/contacts apps
   - Check app permissions
   - Update Android apps

## Performance Issues

### Slow Synchronization
**Symptoms**: Sync takes very long time

**Solutions**:
1. **Optimize Sync Settings**
   - Increase sync intervals
   - Enable WiFi-only sync
   - Reduce synchronized collections

2. **Network Optimization**
   - Use faster internet connection
   - Check DNS settings
   - Configure proxy properly

3. **Server Performance**
   - Check server response times
   - Optimize server configuration
   - Consider server upgrade

### High Battery Usage
**Symptoms**: DAVx⁵ drains battery quickly

**Solutions**:
1. **Adjust Sync Frequency**
   - Increase intervals (1-4 hours)
   - Enable charging-only sync
   - Disable push notifications

2. **Battery Optimization**
   - Exclude DAVx⁵ from battery optimization
   - Allow background activity
   - Check Android power management

### High Data Usage
**Symptoms**: Excessive mobile data consumption

**Solutions**:
1. **WiFi-Only Sync**
   - Enable WiFi-only in account settings
   - Disable mobile data sync
   - Monitor data usage

2. **Optimize Sync Content**
   - Sync fewer calendars
   - Reduce contact photo sync
   - Archive old events

## Data Problems

### Duplicate Entries
**Symptoms**: Same events/contacts appear multiple times

**Solutions**:
1. **Check Sync Settings**
   - Ensure only one account active per server
   - Verify collection URLs unique
   - Check for multiple DAVx⁵ installations

2. **Clean Up Data**
   - Delete duplicates manually
   - Use server tools to clean data
   - Reset sync and re-sync

### Missing Data
**Symptoms**: Events/contacts disappear

**Solutions**:
1. **Check Sync Status**
   - Force full sync
   - Check server data integrity
   - Verify account permissions

2. **Restore from Backups**
   - Restore from server backups
   - Import from local backups
   - Recreate missing items

### Data Corruption
**Symptoms**: Garbled or incorrect data

**Solutions**:
1. **Reset Local Data**
   - Clear DAVx⁵ data (backup first)
   - Reconfigure account
   - Full re-sync from server

2. **Server-Side Issues**
   - Check server database integrity
   - Restore from backups
   - Contact server support

## Notification Issues

### Missing Notifications
**Symptoms**: No reminders for events/tasks

**Solutions**:
1. **Check Android Settings**
   - Enable notifications for calendar/contacts apps
   - Check Do Not Disturb settings
   - Verify app notification permissions

2. **Event Settings**
   - Check event reminder settings
   - Verify calendar notification settings
   - Test with different calendar apps

### Excessive Notifications
**Symptoms**: Too many notification alerts

**Solutions**:
1. **Adjust Notification Settings**
   - Reduce reminder frequency
   - Disable unnecessary alerts
   - Set quiet hours

2. **Calendar App Settings**
   - Configure per-calendar notifications
   - Adjust reminder defaults
   - Use Do Not Disturb features

## Advanced Troubleshooting

### Debug Logging
1. **Enable Debug Mode**
   - Settings > Debug info > Enable logging
   - Reproduce the issue
   - Export logs from Debug info

2. **Analyze Logs**
   - Look for error messages
   - Check network requests
   - Identify failure patterns

### Network Diagnostics
1. **Test Server Connectivity**
   - Use browser to access server
   - Check SSL certificate validity
   - Test authentication manually

2. **Network Tools**
   - Use ping/traceroute to server
   - Check DNS resolution
   - Test different ports/protocols

### Database Issues
1. **Check Database Size**
   - Large databases cause performance issues
   - Clear old data periodically
   - Optimize database settings

2. **Database Corruption**
   - Clear DAVx⁵ data and cache
   - Reinstall app if necessary
   - Restore from clean backup

## Server-Specific Issues

### Nextcloud/ownCloud
- Check app versions compatibility
- Verify CalDAV/CardDAV apps enabled
- Check server logs for errors

### iCloud
- Use app-specific passwords
- Check iCloud account status
- Verify two-factor authentication

### Google
- Enable less secure apps (not recommended)
- Use app-specific passwords
- Check Google account security

### Custom Servers
- Verify CalDAV/CardDAV compliance
- Check server configuration
- Test with different clients

## Getting Help

### Official Support
- **DAVx⁵ GitHub**: Report bugs and issues
- **Documentation**: Check official wiki
- **Forum**: Community discussions

### Information to Provide
When seeking help, include:
- Android version and device
- DAVx⁵ version
- Server software and version
- Debug logs
- Steps to reproduce
- Error messages

### Community Resources
- **F-Droid Forum**: DAVx⁵ discussions
- **Reddit**: r/davx5 or r/CalDAV
- **Mailing List**: DAVx⁵ development list