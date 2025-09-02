# Quick Installation Guide

## For Users (Non-developers)

1. **Download the plugin**: Get the latest release from the releases page
2. **Extract the files**: Unzip the downloaded file
3. **Open Figma**: Launch Figma Desktop application
4. **Install plugin**: 
   - Go to `Plugins` → `Development` → `Import plugin from manifest...`
   - Select the `manifest.json` file from the extracted folder
5. **Use the plugin**: Find "Conduit MCP" in your plugins list

## For Developers

1. **Clone the repository**:
   ```bash
   git clone https://github.com/eonist/conduit-figma-plugin.git
   cd conduit-figma-plugin
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Build the plugin**:
   ```bash
   npm run build:all
   ```

4. **Install in Figma** (same as above step 4-5)

## Requirements

- Figma Desktop App (recommended) or Figma in browser
- For development: Node.js 16 or higher

## Troubleshooting

- **Plugin doesn't appear**: Make sure you selected the correct `manifest.json` file
- **Connection issues**: Ensure the MCP server is running and accessible
- **Build errors**: Check that Node.js version is 16 or higher

## Need Help?

- Check the main [README.md](README.md) for detailed documentation
- Create an issue on GitHub if you encounter problems
