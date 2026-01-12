# Aurora Store Troubleshooting Guide

## Installation Issues

### App Won't Install
**Symptoms**: "App installation blocked" or "Installation failed"

**Solutions**:
1. **Enable Unknown Sources**
   - Go to Settings > Security > Install unknown apps
   - Enable for Aurora Store
   - Try installation again

2. **Check Storage Space**
   - Ensure sufficient storage (2x app size minimum)
   - Clear cache and downloads
   - Move files to external storage

3. **Clear Package Installer Cache**
   - Go to Settings > Apps > Package Installer
   - Clear cache and data
   - Restart device and try again

### Corrupted APK Downloads
**Symptoms**: "App not installed" after download

**Solutions**:
1. **Verify Download Integrity**
   - Check file size matches expected
   - Try downloading again
   - Switch download source in Settings

2. **Clear Aurora Store Cache**
   - Settings > Storage > Clear cache
   - Restart Aurora Store
   - Try download again

## Download Problems

### Slow Downloads
**Symptoms**: Downloads take very long time

**Solutions**:
1. **Check Internet Connection**
   - Switch to WiFi if on mobile data
   - Test speed with other apps
   - Check network restrictions

2. **Change Download Source**
   - Go to Settings > Downloads
   - Switch between Aurora Store and APKPure
   - Try different source

3. **Adjust Download Settings**
   - Reduce concurrent downloads to 1
   - Check download location permissions
   - Clear download queue and retry

### Download Failures
**Symptoms**: Downloads fail with error messages

**Common Errors**:
- **403 Forbidden**: Server blocking requests
  - Switch download source
  - Try different app version
  - Wait and retry later

- **404 Not Found**: App no longer available
  - Check if app was removed from store
  - Try different source
  - Look for alternative apps

- **Connection Timeout**: Network issues
  - Check internet connection
  - Disable VPN if active
  - Try different network

## Update Issues

### Apps Won't Update
**Symptoms**: Updates available but won't install

**Solutions**:
1. **Force Stop App**
   - Go to Settings > Apps > [App Name]
   - Force stop the app
   - Try update again

2. **Clear App Cache/Data**
   - Clear cache first (preserves data)
   - If still failing, clear data (warning: loses settings)
   - Reconfigure app after clearing

3. **Check for Conflicting Apps**
   - Disable other app stores temporarily
   - Check for antivirus interference
   - Try safe mode if possible

### Auto-Update Not Working
**Symptoms**: Manual updates work but auto-update fails

**Solutions**:
1. **Check Auto-Update Settings**
   - Ensure auto-update is enabled
   - Verify WiFi-only setting if on mobile data
   - Check update frequency

2. **Battery Optimization**
   - Disable battery optimization for Aurora Store
   - Allow background activity
   - Check Do Not Disturb settings

3. **Network Restrictions**
   - Ensure background data allowed
   - Check VPN/firewall settings
   - Verify no app restrictions

## App Crashes and Freezes

### Aurora Store Crashes on Startup
**Symptoms**: App closes immediately after opening

**Solutions**:
1. **Clear Cache and Data**
   - Settings > Apps > Aurora Store
   - Clear cache first, then data if needed
   - Restart device

2. **Reinstall App**
   - Uninstall Aurora Store
   - Clear any remaining data
   - Reinstall from trusted source

3. **Check System Compatibility**
   - Verify Android version compatibility
   - Check for system updates
   - Test on different device if possible

### Random Crashes During Use
**Symptoms**: App crashes during browsing or downloads

**Solutions**:
1. **Update Aurora Store**
   - Check for Aurora Store updates
   - Install latest version
   - Restart device

2. **Free Up Memory**
   - Close other apps
   - Clear system cache
   - Restart device

3. **Check for Malware**
   - Run antivirus scan
   - Check recently installed apps
   - Reset app preferences

## Permission Issues

### Storage Access Denied
**Symptoms**: Cannot download or access files

**Solutions**:
1. **Grant Storage Permissions**
   - Settings > Apps > Aurora Store > Permissions
   - Enable Storage permission
   - Restart app

2. **Check Download Location**
   - Ensure download folder exists
   - Verify folder permissions
   - Try different download location

### Install Unknown Apps Blocked
**Symptoms**: Cannot install downloaded APKs

**Solutions**:
1. **Enable Installation Permission**
   - Settings > Apps > Aurora Store
   - Enable "Install unknown apps"
   - Try installation again

2. **Check Android Version**
   - Android 8+: Per-app installation permission
   - Android 7 and below: Global unknown sources
   - Adjust accordingly

## Network and Connectivity

### Cannot Connect to Servers
**Symptoms**: "No internet connection" or server errors

**Solutions**:
1. **Check Internet Connection**
   - Test with other apps
   - Switch networks (WiFi/mobile)
   - Disable VPN temporarily

2. **Firewall/Antivirus**
   - Disable firewall temporarily
   - Check antivirus settings
   - Add Aurora Store to exceptions

3. **Proxy/VPN Issues**
   - Disable proxy settings
   - Try different VPN server
   - Check corporate network restrictions

### SSL Certificate Errors
**Symptoms**: Certificate validation failures

**Solutions**:
1. **Update Device Certificates**
   - Check for system updates
   - Update Google Play Services
   - Clear credential storage

2. **Check Date/Time**
   - Incorrect date/time causes certificate errors
   - Sync time automatically
   - Check timezone settings

## Performance Issues

### App Runs Slowly
**Symptoms**: Lag, freezing, slow responses

**Solutions**:
1. **Clear Cache**
   - Clear Aurora Store cache
   - Clear system cache
   - Free up storage space

2. **Close Background Apps**
   - Close unnecessary apps
   - Check running services
   - Restart device

3. **Update Device**
   - Install system updates
   - Update Aurora Store
   - Check for app optimizations

### High Battery Usage
**Symptoms**: Aurora Store drains battery quickly

**Solutions**:
1. **Background Activity**
   - Disable unnecessary background sync
   - Check location permissions
   - Limit auto-update frequency

2. **Battery Optimization**
   - Don't optimize Aurora Store battery usage
   - Allow unrestricted background activity
   - Monitor battery usage in settings

## Account and Login Issues

### Spoof Device Not Working
**Symptoms**: Cannot change device fingerprint

**Solutions**:
1. **Clear App Data**
   - Clear Aurora Store data
   - Reconfigure spoof settings
   - Test with different device

2. **Check Network**
   - Some networks block spoofing
   - Try different connection
   - Disable VPN

### Anonymous Login Issues
**Symptoms**: Cannot create anonymous account

**Solutions**:
1. **Check Network Connection**
   - Stable internet required
   - Try different network
   - Disable VPN/firewall

2. **Server Issues**
   - Check Aurora Store status
   - Try again later
   - Contact support if persistent

## Advanced Troubleshooting

### Debug Mode
1. **Enable Debug Logging**
   - Settings > Advanced > Debug mode
   - Reproduce the issue
   - Export logs for analysis

2. **Collect System Information**
   - Android version
   - Device model
   - Aurora Store version
   - Error messages/logs

### Factory Reset (Last Resort)
1. **Backup Important Data**
   - Export settings if possible
   - Backup downloaded APKs
   - Note account information

2. **Reset Aurora Store**
   - Clear all data
   - Uninstall and reinstall
   - Reconfigure from scratch

### Alternative Solutions
- Try different app store (F-Droid, etc.)
- Use browser download method
- Seek community support
- Contact Aurora Store developers

## Getting Help

### Community Resources
- **Aurora Store GitHub**: Report bugs and issues
- **XDA Forums**: Community discussions
- **Reddit**: r/AuroraStore subreddit
- **Telegram Groups**: Community support

### Information to Provide
When seeking help, include:
- Android version and device model
- Aurora Store version
- Steps to reproduce the issue
- Error messages or screenshots
- Debug logs if available