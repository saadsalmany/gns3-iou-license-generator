# GNS3 IOU License Generator

Generate valid Cisco IOU license keys for GNS3.

## Usage

```bash
python3 CiscoIOUKeygen.py
```

This creates an `iourc` file with your license.

## GNS3 Setup

1. Place IOU `.bin` files in `~/GNS3/images/IOU/`
2. Make them executable: `chmod +x *.bin`
3. Run the keygen script
4. In GNS3: Edit → Preferences → IOS on UNIX → paste license or browse to `iourc` file

## Fix for "Invalid IOU license key" Error

If you get license errors:
- Regenerate the license with this script
- Update it in GNS3 preferences
- Restart GNS3
