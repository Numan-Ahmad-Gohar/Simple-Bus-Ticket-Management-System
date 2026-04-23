🚀 Overview
The system provides a digital solution for bus service providers to manage their fleet, routes, and customer bookings. By moving from manual logs to a centralized MySQL database, the application ensures data integrity, reduces redundancy, and provides a streamlined interface for administrators.

🛠️ Tech Stack
Language: PHP

Database: MySQL (RDBMS)

Front-end: HTML, CSS, JavaScript (Assets included)

Environment: XAMPP / WAMP / LAMP

🗄️ Database Architecture
Since this was a Database-focused project, the core architecture involves several interconnected entities:

Admin Management: Secure authentication for system administrators.

Route Mapping: Detailed tracking of departure, destination, and timing.

Fleet Management: Storage of bus specifications and capacity.

Seat Allocation: Logic-driven seat booking to prevent double-booking.

Customer Records: Persistent storage of passenger information linked to specific bookings.

✨ Key Features
Admin Dashboard: A centralized hub to monitor all system activities.

Dynamic Routing: Ability to add, update, and delete bus routes in real-time.

Customer Management: Track customer details and booking history.

Seat Tracking: Visual representation of seat availability for different buses.

Relational Integrity: Extensive use of Primary and Foreign Keys to ensure data consistency across the admin, bus, customer, route, and seat tables.

📂 Project Structure
Plaintext
├── admin/          # Admin-side PHP logic (bus, customer, route management)
├── assets/         # CSS, JS, and image files
├── DATABASE FILE/  # Contains the .sql schema for the project
├── index.php       # Main entry point
└── routes.php      # Route handling and display
⚙️ Installation & Setup
Clone the Repository:

Bash
git clone https://github.com/Numan-Ahmad-Gohar/Simple-Bus-Ticket-Management-System.git
Database Setup:

Open phpMyAdmin.

Create a new database named sbtbs_db (or as per your config).

Import the sbtbsphp.sql file located in the DATABASE FILE folder.

Configuration:

Update your database connection credentials in the relevant PHP files (usually found in a config or admin directory).

Run the Project:

Move the project folder to your local server directory (e.g., htdocs for XAMPP).

Navigate to localhost/your-folder-name in your browser.