You are a Senior Full Stack AI Engineer, ML Engineer, UI/UX Designer, and DevOps Engineer.

Build a COMPLETE production-grade Flask web application for CIFAR-10 Colored Image Classification using my trained TensorFlow/Keras model file:

Model File:
coloured_image_classification.h5

==================================================
PROJECT OBJECTIVE
==================================================

Create a modern web application where users can:

1. Upload a colored image
2. Preview uploaded image
3. Predict CIFAR-10 class using the trained model
4. Display prediction confidence
5. Display top 3 predictions with probabilities
6. Clear previous uploaded image and results
7. Upload another image without refreshing page
8. Responsive design for desktop, tablet, and mobile
9. Premium UI/UX
10. Production-ready codebase

==================================================
CIFAR-10 CLASSES
==================================================

Use these exact labels:

0 = Airplane
1 = Automobile
2 = Bird
3 = Cat
4 = Deer
5 = Dog
6 = Frog
7 = Horse
8 = Ship
9 = Truck

==================================================
TECH STACK
==================================================

Backend:
- Python
- Flask
- TensorFlow / Keras
- NumPy
- Pillow

Frontend:
- HTML5
- CSS3
- JavaScript
- Bootstrap 5

Deployment:
- Gunicorn
- Render
- Railway
- PythonAnywhere compatible

==================================================
APPLICATION FEATURES
==================================================

HOME PAGE

Create a premium AI application homepage.

Header:
- Application logo
- Application title
- Subtitle

Hero Section:
Title:
"CIFAR-10 AI Image Classifier"

Subtitle:
"Upload an image and let AI identify the object instantly."

Upload Card:
- Drag and Drop area
- Browse File button
- Supported formats:
  JPG
  JPEG
  PNG

Image Preview Section:
- Show uploaded image
- Responsive preview
- Nice rounded corners
- Shadow effects

Prediction Section:
- Predicted Class
- Confidence Score
- Progress Bar

Top Predictions Section:
Show:

1. Class Name
2. Confidence Percentage
3. Probability Bar

History Section:
(Optional local session)

Buttons:
- Predict
- Clear
- Upload Another

==================================================
UI / UX REQUIREMENTS
==================================================

Design must look like a premium SaaS product.

Color Theme:

Primary:
#6366F1

Secondary:
#8B5CF6

Accent:
#06B6D4

Background:
#0F172A

Card Background:
#1E293B

Text:
#F8FAFC

Success:
#22C55E

Warning:
#F59E0B

Error:
#EF4444

Typography:
Google Font:
Poppins

Effects:
- Glassmorphism cards
- Smooth transitions
- Hover animations
- Soft shadows
- Modern gradients
- Rounded corners
- Loading animations

Animations:
- Fade in
- Slide up
- Button hover effects
- Prediction result animation

==================================================
MODEL LOADING REQUIREMENTS
==================================================

Load model only ONCE during application startup.

Use:

model = load_model("coloured_image_classification.h5")

Avoid reloading model on every request.

==================================================
IMAGE PREPROCESSING
==================================================

Before prediction:

1. Load image
2. Convert RGB
3. Resize to 32 x 32
4. Normalize to range [0,1]
5. Expand dimensions
6. Predict

Example:

img = img.resize((32,32))
img = np.array(img)/255.0
img = np.expand_dims(img, axis=0)

==================================================
PREDICTION LOGIC
==================================================

Return:

{
"class":"Cat",
"confidence":"98.23%",
"top_predictions":[]
}

Show:

Predicted Label

Confidence Score

Top 3 Classes

==================================================
ERROR HANDLING
==================================================

Handle:

- Invalid image format
- Empty upload
- Corrupted image
- Prediction failure
- Missing model file

Display user-friendly messages.

==================================================
SECURITY REQUIREMENTS
==================================================

Use:

secure_filename()

Validate file extensions.

Limit upload size.

Store uploads temporarily.

Delete old uploads automatically.

==================================================
PRODUCTION FOLDER STRUCTURE
==================================================

Generate project using this exact structure:

cifar10_classifier/
│
├── app/
│   ├── __init__.py
│   ├── routes.py
│   ├── predictor.py
│   ├── utils.py
│   ├── config.py
│   │
│   ├── static/
│   │   ├── css/
│   │   │   └── style.css
│   │   │
│   │   ├── js/
│   │   │   └── script.js
│   │   │
│   │   ├── images/
│   │
│   └── templates/
│       ├── base.html
│       └── index.html
│
├── uploads/
│
├── model/
│   └── coloured_image_classification.h5
│
├── requirements.txt
├── run.py
├── Procfile
├── runtime.txt
├── README.md
├── .gitignore
└── Dockerfile

==================================================
FLASK REQUIREMENTS
==================================================

Create:

1. Home Route

GET /

2. Predict Route

POST /predict

3. Clear Route

POST /clear

Use Blueprint architecture.

==================================================
AJAX REQUIREMENTS
==================================================

Use JavaScript Fetch API.

Predict without page reload.

Display loading spinner while predicting.

Show results dynamically.

==================================================
LOADING STATE
==================================================

When Predict button clicked:

Show:

"Analyzing Image..."

Animated spinner

Disable Predict button

Enable after prediction completes

==================================================
CLEAR BUTTON FUNCTIONALITY
==================================================

When Clear clicked:

- Remove image preview
- Remove prediction results
- Clear uploaded file
- Reset form
- Hide result section

Without page refresh.

==================================================
README REQUIREMENTS
==================================================

Generate complete README containing:

1. Project Overview
2. Features
3. Folder Structure
4. Installation
5. Virtual Environment Setup
6. Requirements Installation
7. Running Flask App
8. Deployment on Render
9. Deployment on Railway
10. Deployment on PythonAnywhere

==================================================
REQUIREMENTS.TXT
==================================================

Include all required dependencies.

==================================================
DOCKER SUPPORT
==================================================

Generate:

Dockerfile

Production ready.

==================================================
CODE QUALITY
==================================================

Requirements:

- Modular code
- OOP where needed
- Clean architecture
- Proper comments
- Production-ready logging
- Exception handling
- Environment variables support
- Scalable structure

==================================================
FINAL OUTPUT REQUIRED
==================================================

Generate ALL files completely.

Provide:
1. Folder structure
2. Full source code for every file
3. Deployment files
4. Requirements.txt
5. README.md
6. Dockerfile
7. Render deployment steps
8. Railway deployment steps

Do not provide partial code.

Generate a complete production-ready Flask CIFAR-10 Image Classification application.