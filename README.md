# Live Number Plate Decoder & Vehicle Management System

## 📌 Project Overview

The **Live Number Plate Decoder and Vehicle Management System** is a Python-based web application that uses Optical Character Recognition (OCR) to recognize vehicle registration numbers through a live camera feed.

The application captures vehicle images, processes them using OpenCV, and extracts number plate text using EasyOCR. It then checks the recognized number against a MySQL database to retrieve vehicle information.

The system also provides vehicle management functionality, allowing users to add, delete, and view registered vehicles. When a registered vehicle is recognized, the application automatically deducts ₹50 from its stored balance if sufficient funds are available and records the transaction.

## ✨ Key Features

- **Live Camera Access:** Captures vehicle images using a webcam or supported camera.
- **Number Plate Recognition:** Uses EasyOCR to recognize alphanumeric text from vehicle number plates.
- **Image Processing:** Uses OpenCV for grayscale conversion, noise reduction, and image enhancement.
- **Vehicle Information Retrieval:** Fetches vehicle details from the MySQL database.
- **Automatic Balance Deduction:** Deducts ₹50 when a registered vehicle is successfully recognized and has sufficient balance.
- **Transaction Management:** Stores transaction details and remaining balances.
- **Add Vehicle:** Registers new vehicles with their number plate, owner name, model, and balance.
- **Delete Vehicle:** Removes vehicle records from the database.
- **View All Vehicles:** Displays registered vehicle information.
- **Confidence Score:** Displays the OCR recognition confidence.
- **User-Friendly Interface:** Provides a responsive web interface using HTML, CSS, and JavaScript.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| OpenCV | Image processing |
| EasyOCR | Number plate text recognition |
| NumPy | Image data processing |
| MySQL | Database management |
| HTML5 | Web page structure |
| CSS3 | Styling and responsive design |
| JavaScript | Camera access and frontend interactions |

## ⚙️ Project Workflow

1. The application accesses the camera through the browser.
2. The camera captures a live image of the vehicle.
3. The captured image is sent to the Flask backend.
4. OpenCV preprocesses the image using grayscale conversion, bilateral filtering, and contrast enhancement.
5. EasyOCR extracts text from the processed image.
6. The extracted text is filtered and formatted as an uppercase vehicle number.
7. The application searches for the recognized number plate in the MySQL database.
8. If the vehicle is registered, its owner details, model, and balance are retrieved.
9. If the balance is at least ₹50, the amount is deducted and a transaction record is created.
10. The result and vehicle information are displayed on the web interface.

## 🏗️ Project Structure

```text
numberplate/
│
├── app.py
│   └── Flask backend and application logic
│
├── templates/
│   └── index.html
│       └── Frontend user interface
│
├── README.md
│   └── Project documentation
│
├── requirements.txt
│   └── Python dependencies
│
└── .gitignore
    └── Files excluded from Git
```

## 🗄️ Database Design

The project uses MySQL with a database named `world`.

### 1. Vehicles Table

Stores registered vehicle information.

| Column | Data Type | Description |
|---|---|---|
| id | INT | Primary key |
| number_plate | VARCHAR(20) | Unique vehicle registration number |
| owner_name | VARCHAR(100) | Vehicle owner's name |
| model_name | VARCHAR(100) | Vehicle model |
| balance | DECIMAL(10,2) | Available balance |
| created_at | TIMESTAMP | Record creation time |

### 2. Transactions Table

Stores vehicle transaction information.

| Column | Data Type | Description |
|---|---|---|
| id | INT | Primary key |
| number_plate | VARCHAR(20) | Vehicle registration number |
| amount | DECIMAL(10,2) | Deducted amount |
| remaining_balance | DECIMAL(10,2) | Balance after deduction |
| transaction_time | TIMESTAMP | Transaction timestamp |

**Database Relationship:** The `number_plate` column in the vehicles table is referenced by the `number_plate` column in the transactions table through a foreign key.

## 🚀 Installation and Setup

### Prerequisites

Make sure you have installed:

- Python 3.9 or later
- MySQL Server
- Git
- A modern web browser
- A webcam or supported camera

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### Step 2: Navigate to the Project Directory

```bash
cd numberplate
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/macOS:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure MySQL

1. Start your MySQL server.
2. Create or configure a MySQL user.
3. Update the database connection settings in `app.py` with your local MySQL credentials.
4. The application automatically creates the `world` database and the required tables when initialized.

### Step 6: Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

Allow camera access when prompted.

**Note:** EasyOCR may download its recognition models during the first execution. Camera access generally requires localhost or an HTTPS connection.

## 🔗 API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Loads the main application page |
| `/add_vehicle` | POST | Adds a new vehicle |
| `/view_vehicles` | GET | Retrieves all registered vehicles |
| `/delete_vehicle` | POST | Deletes a registered vehicle |
| `/decode` | POST | Processes an image and recognizes the number plate |

## 💡 Example Use Case

Suppose a vehicle with registration number `JH02AB1234` is registered in the database with:

- Owner: Rahul Kumar
- Model: Hyundai Creta
- Initial Balance: ₹500

When the camera recognizes the registered number plate, the system checks its balance.

If sufficient balance is available:

- Transaction Amount: ₹50
- Previous Balance: ₹500
- Remaining Balance: ₹450

The updated balance is stored in MySQL, and the transaction is recorded.

*This is an illustrative example, not a record from the uploaded project.*

## ⚠️ Current Limitations

- Recognition accuracy depends on image quality, lighting, and camera angle.
- The current implementation uses OCR text filtering rather than a dedicated vehicle number plate detection model.
- The application currently uses a fixed transaction amount of ₹50.
- The application does not currently include user authentication or role-based access control.
- Recognition can fail when number plates are blurred, obstructed, or poorly illuminated.

## 🔮 Future Enhancements

- Integrate YOLO for more accurate number plate localization.
- Improve OCR accuracy using image preprocessing techniques.
- Add user authentication and admin dashboards.
- Implement transaction history and reporting.
- Support multiple cameras and real-time vehicle monitoring.
- Add downloadable transaction reports.
- Deploy the application to a cloud server.
- Improve validation of recognized vehicle registration numbers.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Python programming and Flask application development.
- Image processing using OpenCV.
- Optical Character Recognition using EasyOCR.
- Database connectivity and CRUD operations using MySQL.
- Frontend and backend integration.
- REST API development and JSON communication.
- Real-time camera integration and image processing.

## 👨‍💻 Author

**Priyanshu Kumar**

B.Tech – Computer Science and Engineering

Haldia Institute of Technology

---

⭐ If you find this project useful, consider giving the repository a star!
