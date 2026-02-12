# ToyPlast Wholesale - Business Management System

A complete wholesale business management system for toys and plastic products. Built with React, TypeScript, Vite, and Tailwind CSS.

---

## 🚀 Features

- 📊 **Dashboard** — KPIs, sales trends, charts, low stock alerts
- 📦 **Inventory Management** — Products, categories, SKU generation, stock tracking
- 🧾 **Billing & Invoicing** — Create/edit/delete invoices, auto-calculations, GST, print/PDF
- 🛒 **Purchase Management** — Record purchases, auto-update stock, supplier payments
- 👥 **Customer Management** — Profiles, credit limits, outstanding balances
- 🚚 **Supplier Management** — Contact details, pending payments
- 📈 **Reports & Analytics** — Sales, product, category, customer, profit, stock reports with CSV export
- ⚙️ **Settings** — Company info, print settings (5 styles, 6 page sizes, 5 color schemes), user management
- 🖨️ **Advanced Printing** — Multiple print styles, page sizes (A4/A5/Letter/Legal/Thermal), configurable elements
- 💾 **Data Backup** — Export/Import all data as JSON backup file

---

## 📋 Login Credentials

| Username | Password  | Role  |
|----------|-----------|-------|
| admin    | admin123  | Admin |

---

## 🛠️ Installation Guide

### Prerequisites

Make sure you have the following installed on your computer:

1. **Node.js** (version 18 or higher)
   - Download from: https://nodejs.org/
   - Choose the **LTS** version
   - After installing, verify by opening terminal/command prompt and typing:
     ```bash
     node --version
     npm --version
     ```

2. **Git** (optional, for cloning)
   - Download from: https://git-scm.com/

---

### Method 1: Quick Start (Recommended)

#### Step 1: Download the Project
Download the project files as a ZIP and extract them, or clone via git:
```bash
git clone <your-repository-url>
cd toyplast-wholesale
```

#### Step 2: Install Dependencies
Open a terminal/command prompt in the project folder and run:
```bash
npm install
```
This will download all required packages (React, Tailwind, etc.)

#### Step 3: Run in Development Mode
```bash
npm run dev
```
This will start the development server. Open your browser and go to:
```
http://localhost:5173
```

#### Step 4: Build for Production
To create an optimized production build:
```bash
npm run build
```
The built application will be in the `dist/` folder as a single `index.html` file.

#### Step 5: Preview Production Build
```bash
npm run preview
```
This serves the production build locally for testing.

---

### Method 2: Use the Built File Directly

After running `npm run build`, you'll get a single `dist/index.html` file. This file contains the **entire application** and can be:

1. **Opened directly** in any modern browser (Chrome, Firefox, Edge)
2. **Hosted on any web server** (Apache, Nginx, IIS)
3. **Shared via USB/email** — just send the single HTML file
4. **Deployed to cloud** — upload to AWS S3, Azure, Netlify, Vercel, etc.

---

### Method 3: Deploy to a Web Server

#### Option A: Using a Simple HTTP Server
```bash
# Install a simple server
npm install -g serve

# Serve the built app
serve dist
```

#### Option B: Using Nginx
Copy the `dist/index.html` to your Nginx web root:
```bash
sudo cp dist/index.html /var/www/html/
```

#### Option C: Using Apache
Copy the `dist/index.html` to your Apache web root:
```bash
sudo cp dist/index.html /var/www/html/
```

#### Option D: Deploy to Netlify (Free)
1. Go to https://netlify.com
2. Sign up / Log in
3. Drag and drop the `dist` folder
4. Your app is live!

#### Option E: Deploy to Vercel (Free)
```bash
npm install -g vercel
vercel
```

---

## 📁 Project Structure

```
toyplast-wholesale/
├── index.html              # Entry HTML file
├── package.json            # Dependencies and scripts
├── vite.config.ts          # Vite configuration
├── tsconfig.json           # TypeScript configuration
├── README.md               # This file
├── src/
│   ├── main.tsx            # React entry point
│   ├── App.tsx             # Main application component
│   ├── index.css           # Tailwind CSS imports
│   ├── types.ts            # TypeScript type definitions
│   ├── store.ts            # Data storage (localStorage)
│   ├── utils/
│   │   └── cn.ts           # Utility functions
│   ├── context/
│   │   └── AppContext.tsx   # Global state management
│   ├── components/
│   │   └── Layout.tsx       # Sidebar layout component
│   └── pages/
│       ├── Login.tsx        # Login page
│       ├── Dashboard.tsx    # Dashboard with charts
│       ├── Inventory.tsx    # Product management
│       ├── Billing.tsx      # Invoice management
│       ├── Purchases.tsx    # Purchase management
│       ├── Customers.tsx    # Customer management
│       ├── Suppliers.tsx    # Supplier management
│       ├── Reports.tsx      # Reports & analytics
│       └── Settings.tsx     # System settings
```

---

## 💾 Data Storage

- All data is stored in your browser's **localStorage**
- Data persists between sessions (until browser data is cleared)
- Use **Settings → Data Backup** to export/import your data as JSON files
- **Always keep regular backups** by downloading the JSON export

### Backup & Restore

1. Go to **Settings** → **Data Backup** tab
2. Click **"Download Backup"** to save all data as a JSON file
3. To restore, click **"Import Backup"** and select your JSON backup file

---

## 🔧 Technology Stack

| Technology      | Purpose              |
|----------------|----------------------|
| React 19       | UI Framework         |
| TypeScript     | Type Safety          |
| Vite 7         | Build Tool           |
| Tailwind CSS 4 | Styling              |
| Recharts       | Charts & Graphs      |
| Lucide React   | Icons                |
| LocalStorage   | Data Persistence     |

---

## 📞 Support

For any issues or questions:
1. Check the browser console (F12 → Console) for errors
2. Try clearing localStorage and reloading (Settings → Reset All Data)
3. Make sure you're using a modern browser (Chrome, Firefox, Edge)

---

## 📝 License

This software is proprietary. All rights reserved.

---

**Built with ❤️ for Wholesale Business Management**
