365Vault 💰

Save a Little. Build a Lot.

365Vault is a simple, interactive 365-day savings challenge that helps users build a consistent saving habit by completing daily financial goals.

Choose any amount from ₹1 to ₹365, save that amount, and mark the corresponding number as completed. Watch your savings grow throughout the year.

---

✨ Features

- 365 Savings Tiles: A complete grid containing numbers from 1 to 365.
- Flexible Savings: Choose any number in any order.
- Automatic Calculation: Your total savings are calculated automatically.
- Visual Progress Tracking: Monitor your savings progress with a progress bar.
- Completion Indicators: Completed savings tiles turn red and display a strike-through.
- Undo Functionality: Click a completed tile again to reverse its status.
- Local Storage: Progress is automatically saved in your browser.
- Backup & Restore: Export and import your savings progress using JSON files.
- Responsive Design: Works on desktop, tablets and mobile devices.

🎯 The 365-Day Savings Challenge

The objective is to complete all 365 savings numbers.

Each number represents the amount of money you save.

Number| Amount to Save
1| ₹1
25| ₹25
100| ₹100
200| ₹200
365| ₹365

Total savings after completing all 365 numbers:

₹1 + ₹2 + ₹3 + ... + ₹365 = ₹66,795

Users can complete the numbers in any order according to their financial situation.

---

🖥️ Tech Stack

Technology| Purpose
HTML5| Application structure
CSS3| Styling and responsive layout
JavaScript| Application functionality
LocalStorage| Local progress persistence
GitHub| Source code management
Vercel| Deployment and hosting
Supabase (planned)| Authentication and cloud database

---

📂 Project Structure

365vault/
│
├── index.html
├── README.md
└── .gitignore

Future project structure when authentication and database integration are implemented:

365vault/
│
├── index.html
├── README.md
├── .gitignore
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── src/
│   ├── auth.js
│   ├── database.js
│   └── savings.js
│
└── config/
    └── supabase.example.js

---

🚀 Getting Started

1. Clone the repository

git clone https://github.com/YOUR-USERNAME/365vault.git

2. Navigate into the project

cd 365vault

3. Run the application

Open "index.html" in your browser.

Alternatively, use the VS Code Live Server extension.

---

☁️ Deployment on Vercel

365Vault can be deployed as a static website.

1. Push your project to GitHub.
2. Sign in to "Vercel" (https://vercel.com/).
3. Select Add New Project.
4. Import the 365Vault GitHub repository.
5. Keep the framework preset as Other.
6. Leave the build command and output directory empty/default.
7. Deploy the project.

Your application will receive a public Vercel URL.

---

🔐 Authentication & Cloud Database (Planned)

The next development phase will introduce Supabase integration.

Planned authentication features

- User registration
- Email and password login
- Logout functionality
- Password recovery
- Persistent user sessions
- Individual user savings accounts

Planned database functionality

Each authenticated user will have an individual savings record.

The database will store:

- User ID
- Completed savings numbers
- Completion timestamps
- Account creation date

Database security

Supabase Row Level Security (RLS) will ensure that users can only access and modify their own savings records.

Cloud synchronization will allow users to access their savings progress from multiple devices.

Note: Authentication and cloud synchronization are planned features and are not implemented in the current local-storage version.

---

🔒 Privacy & Security

365Vault aims to follow basic security best practices.

- No financial transactions are processed by the application.
- The application does not connect to bank accounts.
- Local progress is stored in browser storage.
- Future cloud functionality will use authenticated database access and Row Level Security.
- Supabase service-role keys must never be exposed in frontend code.

---

🛠️ Future Roadmap

- [x] Build the 365-number savings grid.
- [x] Implement savings calculations.
- [x] Add visual completion indicators.
- [x] Implement browser-based data persistence.
- [x] Add JSON backup and restore.
- [ ] Introduce Supabase authentication.
- [ ] Implement cloud database storage.
- [ ] Add cross-device synchronization.
- [ ] Create individual user dashboards.
- [ ] Add savings history and statistics.
- [ ] Introduce multiple savings challenges.
- [ ] Add yearly savings reports.

---

🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a Pull Request.

Please keep contributions focused, readable and consistent with the project's existing architecture.

---

## 📜 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details..

---

👨‍💻 Project

365Vault

Every number brings you closer to your goal.

Repository: "365vault"

Built to make saving money simple, visual and consistent.
