# MCWebAPI Wiki Files

This directory contains markdown files for the MCWebAPI GitHub Wiki.

## How to Upload to GitHub Wiki

### Option 1: Manual Upload (Recommended for First Time)

1. Go to your GitHub repository: https://github.com/addavriance/mcwebapi

2. Click on the "Wiki" tab (or go to https://github.com/addavriance/mcwebapi/wiki)

3. Click "Create the first page" if the wiki doesn't exist yet

4. For each markdown file in this directory:
   - Click "New Page" in the wiki
   - Use the filename without `.md` extension as the page title (e.g., `Home`, `Block-Operations`)
   - Copy and paste the content from the markdown file
   - Click "Save Page"

### Option 2: Clone and Push (Faster for Multiple Files)

1. Clone the wiki repository:
   ```bash
   git clone https://github.com/addavriance/mcwebapi.wiki.git
   cd mcwebapi.wiki
   ```

2. Copy all markdown files from this directory to the cloned wiki directory:
   ```bash
   cp ../wiki/*.md .
   ```

3. Commit and push:
   ```bash
   git add .
   git commit -m "Add comprehensive documentation"
   git push origin master
   ```

Note: The wiki repository will only be available after you create the first wiki page through the GitHub web interface.

## Wiki Structure

The wiki includes the following pages:

### Main Pages
- **Home.md** - Main landing page with overview and quick start
- **Examples.md** - Practical code examples for common use cases

### API Reference
- **Block-Operations.md** - Working with blocks and inventories
- **Entity-Management.md** - Spawning and controlling entities
- **Player-Operations.md** - Managing players, inventory, and effects
- **Level-Management.md** - World settings and properties
- **Scoreboard.md** - Objectives, teams, and scores
- **Server-Management.md** - Server administration and monitoring

## Customization

Feel free to edit any of these files before uploading:
- Add your server's specific examples
- Update URLs and links
- Add custom sections or pages
- Modify formatting and styling

## Links in Wiki

GitHub Wiki automatically converts:
- `[Page Title](Page-Name)` to wiki page links
- `[Link Text](https://example.com)` to external links

Make sure all internal wiki links use the format `[Display Text](Page-Name)` without the `.md` extension.

## Troubleshooting

### Wiki Tab Not Visible
- Go to repository Settings > General
- Scroll down to "Features"
- Check "Wikis" to enable wiki functionality

### Can't Clone Wiki Repository
- You need to create at least one page through the web interface first
- After creating the first page, the wiki repository will be available for cloning

## Need Help?

If you need to make changes to the wiki structure or add new pages, you can:
1. Edit the markdown files in this directory
2. Re-upload them to GitHub Wiki
3. Or use git to manage the wiki repository like a regular git repo

For more information on GitHub Wikis, see:
https://docs.github.com/en/communities/documenting-your-project-with-wikis
