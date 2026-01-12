# DAVx⁵ Configuration Guide

## Account Configuration

### Adding CalDAV/CardDAV Accounts

#### Nextcloud/ownCloud Setup
1. **Server URL**: Enter full URL (e.g., `https://cloud.example.com`)
2. **Username**: Your server username
3. **Password**: App password (recommended) or regular password
4. **Select Services**: Choose Calendars, Contacts, Tasks

#### iCloud Setup
1. **Apple ID**: Enter your Apple ID email
2. **Password**: App-specific password (required)
3. **Two-Factor**: Complete 2FA verification
4. **Services**: Select iCloud services to sync

#### Google Setup
1. **Google Account**: Enter Gmail address
2. **Password**: App password or regular password
3. **Permissions**: Grant calendar/contact access
4. **Services**: Choose what to synchronize

### Advanced Account Settings

#### Connection Settings
- **Base URL**: Custom server path
- **Port**: Custom port (default 443 for HTTPS)
- **Authentication**: Basic, Digest, or OAuth
- **SSL/TLS**: Certificate validation options

#### Sync Settings
- **Sync Interval**: 15min to 24h or Manual
- **WiFi Only**: Restrict to WiFi networks
- **Charging Only**: Sync only when charging
- **Background Sync**: Enable/disable background sync

## Synchronization Configuration

### Sync Intervals
- **Push**: Real-time sync (server-dependent)
- **Pull**: Periodic sync (15min - 24h)
- **Manual**: On-demand sync only
- **Smart**: Adaptive based on usage

### Data Types Configuration

#### Calendar Sync
- **Event Details**: Title, description, location, attendees
- **Reminders**: Alarms and notifications
- **Recurring Events**: Repeating event support
- **Attachments**: File attachments (server-dependent)

#### Contact Sync
- **Contact Fields**: Name, phone, email, address
- **Groups**: Contact group synchronization
- **Photos**: Contact photo sync
- **Custom Fields**: Extended contact properties

#### Task Sync
- **Task Lists**: Multiple task list support
- **Due Dates**: Deadline tracking
- **Priorities**: Task priority levels
- **Completion**: Task completion status

### Conflict Resolution
- **Server Wins**: Server data takes precedence
- **Client Wins**: Local data takes precedence
- **Manual**: User chooses for each conflict
- **Latest**: Most recently modified wins

## Notification Settings

### Sync Notifications
- **Success Notifications**: Show when sync completes
- **Error Notifications**: Alert on sync failures
- **Progress Notifications**: Show sync progress
- **Quiet Hours**: Disable notifications during specified times

### Event Notifications
- **Calendar Reminders**: Show event notifications
- **Task Reminders**: Alert for due tasks
- **Override Do Not Disturb**: Allow notifications in quiet mode
- **Notification Sound**: Custom notification sounds

## Privacy and Security

### Authentication Methods
- **Basic Auth**: Username/password (HTTPS required)
- **Digest Auth**: Secure password hashing
- **OAuth 2.0**: Token-based authentication
- **Client Certificates**: Certificate-based auth

### Encryption Settings
- **SSL/TLS**: Always use HTTPS
- **Certificate Pins**: Pin server certificates
- **Client Certificates**: Mutual TLS authentication
- **End-to-End**: Server-side encryption

### Data Handling
- **Local Storage**: Encrypted local database
- **Cache Management**: Automatic cache cleanup
- **Data Retention**: How long to keep deleted items
- **Backup Options**: Export/import settings

## Performance Optimization

### Network Settings
- **Timeout Values**: Connection/request timeouts
- **Retry Logic**: Failed request retry attempts
- **Bandwidth Limits**: Throttle sync speed
- **Proxy Support**: HTTP/SOCKS proxy configuration

### Battery Optimization
- **Background Limits**: Android battery restrictions
- **Sync Scheduling**: Optimize sync timing
- **Data Compression**: Reduce transfer size
- **Incremental Sync**: Only sync changes

### Storage Optimization
- **Database Size**: Monitor local database size
- **Cache Limits**: Set maximum cache size
- **Cleanup Rules**: Automatic old data removal
- **Compression**: Compress stored data

## Advanced Features

### Debug and Logging
- **Debug Mode**: Enable detailed logging
- **Log Levels**: Control logging verbosity
- **Log Export**: Save logs for analysis
- **Remote Logging**: Send logs to server

### Integration Settings
- **Tasker Integration**: Automate sync operations
- **Intent API**: Third-party app integration
- **Widget Configuration**: Customize home screen widgets
- **Quick Settings**: Add to Android quick settings

### Custom Server Support
- **WebDAV Extensions**: Advanced server features
- **Custom Properties**: Non-standard data fields
- **Bulk Operations**: Batch data operations
- **Server Discovery**: Auto-detect server capabilities

## Troubleshooting Configuration

### Connection Issues
1. **Test Server Connectivity**
   - Use browser to verify server access
   - Check DNS resolution
   - Verify SSL certificates
   - Test authentication

2. **Network Configuration**
   - Check proxy settings
   - Verify firewall rules
   - Test different networks
   - Check VPN compatibility

### Sync Problems
1. **Debug Logging**
   - Enable debug mode
   - Perform sync operation
   - Export and analyze logs
   - Identify error patterns

2. **Data Conflicts**
   - Review conflict resolution settings
   - Check server permissions
   - Verify data integrity
   - Clean up duplicate entries

### Performance Issues
1. **Monitor Resource Usage**
   - Check battery consumption
   - Monitor data usage
   - Review sync frequency
   - Optimize settings

2. **Database Maintenance**
   - Clear app cache
   - Rebuild database
   - Export/import data
   - Reset sync state

## Backup and Recovery

### Configuration Backup
1. **Export Settings**
   - Go to Settings > Backup
   - Export account configurations
   - Save to secure location
   - Include encryption if desired

2. **Data Backup**
   - Export calendar data (ICS)
   - Export contacts (VCF)
   - Backup task lists
   - Save to external storage

### Recovery Procedures
1. **Restore Configuration**
   - Import settings backup
   - Reconfigure accounts
   - Test synchronization
   - Verify data integrity

2. **Data Recovery**
   - Import calendar/contact files
   - Restore from server backups
   - Rebuild local database
   - Sync missing data

## Maintenance Tasks

### Regular Maintenance
- **Update App**: Keep DAVx⁵ updated
- **Server Updates**: Update server software
- **Certificate Renewal**: Monitor SSL certificates
- **Account Audit**: Review account permissions

### Health Checks
- **Sync Status**: Monitor sync success
- **Error Logs**: Review error patterns
- **Performance Metrics**: Track sync performance
- **Storage Usage**: Monitor database size

### Cleanup Procedures
- **Remove Old Data**: Delete unused calendars/contacts
- **Clear Cache**: Regular cache cleanup
- **Optimize Database**: Rebuild database periodically
- **Log Rotation**: Manage log file sizes