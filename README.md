# Webflow Find & Replace Extension

A powerful Webflow Designer Extension that allows you to search through all text content on a website and find/replace instances with easy navigation controls.

## Features

- 🔍 **Multi-Page Search**: Search through current page OR all pages in your Webflow project
- 🌐 **Project-Wide Replace**: Make changes across your entire website at once
- ⬅️➡️ **Navigate Instances**: Use arrow buttons to move between found instances
- ✏️ **Replace Current**: Replace one instance at a time
- 🔄 **Replace All**: Replace all instances at once (even across pages!)
- 📊 **Live Counter**: Shows current position (e.g., "3 of 15")
- 🎯 **Auto-Select**: Automatically selects each element and navigates to its page
- 📄 **Page Display**: Shows which page each instance is on
- ⏱️ **Progress Tracking**: Visual progress bar when searching multiple pages

## Installation

### Option 1: Local Development

1. **Install Webflow CLI** (if not already installed):
   ```bash
   npm install -g @webflow/webflow-cli
   ```

2. **Authenticate**:
   ```bash
   webflow auth
   ```

3. **Create extension folder structure**:
   ```
   find-replace-extension/
   ├── manifest.json
   └── index.html
   ```

4. **Copy the files**:
   - Copy `manifest.json` to the extension folder
   - Rename `webflow-find-replace.html` to `index.html` and copy it to the extension folder

5. **Initialize the extension**:
   ```bash
   cd find-replace-extension
   webflow extension init
   ```

6. **Start development server**:
   ```bash
   webflow extension serve
   ```

7. **Install in Webflow**:
   - Open your Webflow Designer
   - Go to Apps panel
   - Click "Development apps" 
   - Your extension should appear there

### Option 2: Production Deployment

1. **Bundle your extension**:
   ```bash
   webflow extension bundle
   ```

2. **Register your extension**:
   ```bash
   webflow extension register
   ```

3. **Submit for review** (optional):
   - Submit to Webflow marketplace for public distribution

## How to Use

1. **Open the extension** in the Webflow Designer's Apps panel

2. **Choose search scope**: Select either "Current Page Only" or "All Pages in Project"

3. **Enter search term**: Type the text you want to find in the "Find" field

4. **Enter replacement** (optional): Type the replacement text in the "Replace with" field

5. **Click Search**: 
   - For current page: Searches immediately
   - For all pages: Shows progress bar as it searches each page

6. **Navigate**:
   - Use **← →** arrow buttons to move between instances
   - Extension automatically switches to the page containing each instance
   - Each instance will be automatically selected in the Designer
   - Page name is displayed below the navigation
   - Counter shows your position (e.g., "3 of 15")

7. **Replace**:
   - **Replace button**: Replaces the current instance only (auto-navigates to that page)
   - **Replace All button**: Replaces all instances across all pages with progress tracking

## API Reference

The extension uses the Webflow Designer Extension API:

- `Webflow.createExtension()`: Initialize the extension
- `getAllPages()`: Get list of all pages in the project
- `getCurrentPage()`: Get the currently active page
- `setCurrentPage(pageId)`: Navigate to a specific page
- `getRootNode()`: Get the root node of the page
- `getChildren()`: Recursively traverse all elements
- `getTextContent()`: Read text from elements
- `setTextContent()`: Update text content
- `selectElement()`: Highlight element in Designer

## Permissions

This extension requires:
- **Read** permission: To search through text content
- **Write** permission: To replace text content

## Troubleshooting

### Extension not appearing
- Make sure Webflow CLI is properly authenticated
- Check that the development server is running on port 1337
- Verify the manifest.json is valid JSON

### Search not working
- Ensure you're on a published Webflow page (not just a blank canvas)
- Try with simple text first
- Check the browser console for error messages

### Replace not working
- Verify the extension has write permissions
- Make sure the text element is editable (not locked)
- Check that you're not in read-only mode

### Multi-page search is slow
- This is normal - the extension needs to navigate to each page
- Consider using "Current Page Only" for quick searches
- Progress bar shows which page is being processed

## Technical Details

- Built with vanilla JavaScript (no dependencies)
- Uses Webflow Designer Extension API v1
- Supports all text elements (headings, paragraphs, spans, etc.)
- Case-sensitive search
- Regular expressions supported in "Replace All"
- Automatically navigates between pages during search and replace
- Progress tracking for multi-page operations
- Maintains match references across page navigation

## Future Enhancements

- [ ] Case-insensitive search option
- [ ] Regular expression search
- [ ] Search within specific sections
- [ ] Undo/redo functionality
- [ ] Search history
- [ ] Export/import search patterns

## Support

For issues or questions:
- Check Webflow's [Designer Extension documentation](https://developers.webflow.com/docs/designer-extension)
- Review the [API reference](https://developers.webflow.com/docs/designer-extension-api)

## License

MIT License - feel free to modify and distribute
