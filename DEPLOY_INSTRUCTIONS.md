# cPanel Deployment Instructions

## Prerequisites
1. A cPanel hosting account
2. GitHub repository connected to your cPanel account
3. Node.js installed on your cPanel (version 18 or higher recommended)

## Setup Steps

### 1. Enable Git Version Control in cPanel
1. Log into your cPanel account
2. Navigate to **Git Version Control**
3. Click **Create** to add a new repository
4. Fill in the details:
   - **Clone URL**: Your GitHub repository URL (e.g., `https://github.com/yourusername/your-repo.git`)
   - **Repository Path**: `/home/username/repositories/qalbi-investments` (or your preferred path)
   - **Repository Name**: Give it a name (e.g., `qalbi-investments`)
5. Click **Create**

### 2. Configure the Deployment Path
1. Edit the `.cpanel.yml` file in your repository
2. Update the `DEPLOYPATH` to match your cPanel username:
   ```yaml
   - export DEPLOYPATH=/home/YOUR_CPANEL_USERNAME/public_html/
   ```
   - If deploying to a subdirectory: `/home/YOUR_CPANEL_USERNAME/public_html/subdirectory/`

### 3. Set Up Node.js in cPanel
1. In cPanel, go to **Setup Node.js App**
2. Click **Create Application**
3. Configure:
   - **Node.js version**: 18.x or higher
   - **Application mode**: Production
   - **Application root**: Path to your repository (e.g., `repositories/qalbi-investments`)
   - **Application URL**: Your domain or subdomain
4. Click **Create**

### 4. Install Dependencies and Build
1. In cPanel, go to **Terminal** or use SSH
2. Navigate to your repository:
   ```bash
   cd ~/repositories/qalbi-investments
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Build the project:
   ```bash
   npm run build
   ```

### 5. Set Up Environment Variables
1. Create a `.env` file in your repository root (or use cPanel's interface):
   ```bash
   nano .env
   ```
2. Add your environment variables:
   ```
   VITE_SUPABASE_PROJECT_ID=your_project_id
   VITE_SUPABASE_PUBLISHABLE_KEY=your_key
   VITE_SUPABASE_URL=your_url
   ```

### 6. Enable Automatic Deployment
1. Go back to **Git Version Control** in cPanel
2. Find your repository and click **Manage**
3. Click **Pull or Deploy** tab
4. Enable **Automatic Deployment**
5. The `.cpanel.yml` file will now automatically:
   - Build your project when you push to GitHub
   - Copy the built files to your public_html directory

### 7. Manual Deployment (if needed)
If automatic deployment doesn't work, you can deploy manually:

```bash
# SSH into your cPanel
cd ~/repositories/qalbi-investments

# Pull latest changes
git pull origin main

# Install dependencies
npm install

# Build the project
npm run build

# Copy files to public_html
cp -R dist/* ~/public_html/
```

## Important Notes

1. **Build First**: Always build the project before deploying. The `.cpanel.yml` expects the `dist` folder to exist.

2. **Node.js Version**: Ensure your cPanel has Node.js 18+ installed. Check with:
   ```bash
   node --version
   ```

3. **File Permissions**: Make sure your public_html directory has proper write permissions.

4. **Supabase Configuration**: Your Supabase credentials are hardcoded in the client file. For production, consider using environment variables properly.

5. **.htaccess**: The `.htaccess` file handles routing for the single-page application. It's automatically copied during build from the public folder.

6. **Custom Domain**: If using a custom domain, make sure it points to the correct directory in cPanel.

## Troubleshooting

### Build fails on cPanel
- Check Node.js version: `node --version`
- Ensure all dependencies are installed: `npm install`
- Check for errors in the build: `npm run build`

### 404 errors on page refresh
- Verify `.htaccess` file exists in public_html
- Check that mod_rewrite is enabled on your server

### Environment variables not working
- Make sure `.env` file is in the repository root
- Rebuild after changing environment variables

### Automatic deployment not triggering
- Check Git webhook settings in GitHub
- Verify the `.cpanel.yml` file syntax is correct
- Check cPanel error logs

## Alternative: Manual FTP Deployment

If Git deployment doesn't work:

1. Build locally:
   ```bash
   npm install
   npm run build
   ```

2. Upload contents of `dist` folder via FTP to your `public_html` directory

3. Ensure `.htaccess` file is uploaded as well

## Support

For cPanel-specific issues, contact your hosting provider's support team.
