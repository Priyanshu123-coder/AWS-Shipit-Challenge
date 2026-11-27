# Hostel Mess Feedback App

A responsive, single-file dark-mode web application designed for hostel residents to submit, monitor, and evaluate daily mess meal quality (Breakfast, Lunch, Dinner). The application empowers student communities and mess committees with actionable, meal-specific feedback and instant statistics.

---

## 🍽️ The Problem It Solves

Hostel mess systems in universities, colleges, and residential institutions frequently suffer from a persistent communication breakdown:

1. **Unstructured & Scattered Complaints**: Feedback is usually vented informally on messaging groups, social media, or buried in manual paper suggestion books that are seldom reviewed.
2. **Lack of Granular, Meal-Specific Data**: Food quality fluctuates significantly between Breakfast, Lunch, and Dinner. Without categorical ratings, mess managers cannot isolate which preparation shift or menu items require intervention.
3. **Delayed Action & Lack of Transparency**: Traditional feedback loops take days or weeks. Students have no visibility into overall resident sentiment, leading to repeated dissatisfaction and food wastage.
4. **Friction in Submitting Feedback**: Complex multi-field surveys discourage daily participation. Residents need a lightweight, frictionless, and anonymous interface that takes less than 15 seconds to complete immediately following a meal.

### Solution Provided by this App
- **Quick Meal Categorization**: Select specifically between **Breakfast**, **Lunch**, or **Dinner**.
- **Interactive 1–5 Star Rating**: Visually intuitive star-based rating system.
- **Concise, Focused Commentary**: A 300-character comment limit with live counters keeps feedback specific and manageable.
- **Privacy & Anonymity**: Optional name submission ensures students can voice candid feedback freely.
- **Live Aggregated Statistics**: Instant calculation of total review counts, average rating, and meal-by-meal counts.
- **Instant Filtering**: Filter reviews by meal to quickly assess breakfast vs. lunch vs. dinner performance.
- **Persistent Local Storage**: Data is preserved seamlessly in the browser's `localStorage` across reloads without requiring complex database setups.
- **Data Management**: Includes a clear-all feature with a confirmation prompt to reset feedback for new cycles.

---

## 💻 Tech Stack & Design

- **Architecture**: Single-file web application (`index.html`) containing structured HTML5, embedded responsive CSS3, and modern vanilla JavaScript.
- **Theme**: Dark responsive design optimized for smartphones, tablets, and desktop displays.
- **Storage**: Browser `localStorage` API for client-side persistence.
- **Zero Dependencies**: No third-party frameworks, build tools, or external CDNs required.

---

## 🚀 How to Run Locally

Because the application is completely self-contained in a single file, running it locally requires no installation of heavy toolchains.

### Option 1: Direct File Open
1. Clone the repository:
   ```bash
   git clone https://github.com/Priyanshu123-coder/AWS-Shipit-Challenge.git
   cd AWS-Shipit-Challenge
   ```
2. Double-click the `index.html` file or right-click and choose **Open with** -> your preferred browser (Google Chrome, Firefox, Microsoft Edge, Brave, Safari).

### Option 2: Using Python Simple HTTP Server
If you have Python installed:
```bash
# Navigate to the repository directory
cd AWS-Shipit-Challenge

# Start a local web server (Python 3)
python -m http.server 8000
```
Open your browser and navigate to:
```
http://localhost:8000
```

### Option 3: Using Node.js / npx
If you have Node.js installed:
```bash
npx serve .
```

---

## ☁️ How to Deploy on AWS Amplify

[AWS Amplify Hosting](https://aws.amazon.com/amplify/hosting/) provides fully managed global hosting with SSL, CDN acceleration, and Git-based continuous deployment.

### Method 1: Git-Based Continuous Deployment (Recommended)

1. **Push your code to GitHub**:
   Ensure your latest code is committed and pushed to the `main` branch of this repository.

2. **Access AWS Amplify**:
   - Sign in to the [AWS Management Console](https://console.aws.amazon.com/).
   - In the search bar at the top, search for **AWS Amplify** and open the service.

3. **Create a New App**:
   - In the Amplify Console, select **Deploy an app** or **Host web app**.
   - Under repository provider options, select **GitHub** and click **Next**.
   - Authenticate with your GitHub account if prompted, and grant access to the repository `AWS-Shipit-Challenge`.

4. **Select Repository & Branch**:
   - Choose repository: `Priyanshu123-coder/AWS-Shipit-Challenge`
   - Choose branch: `main`
   - Click **Next**.

5. **Configure Build Settings**:
   - Since this is a static single-file web app, no build step or package manager is required.
   - Amplify will automatically detect the static project or generate a default configuration. Ensure the build settings match:
     ```yaml
     version: 1
     frontend:
       phases:
         build:
           commands: []
       artifacts:
         baseDirectory: /
         files:
           - '**/*'
       cache:
         paths: []
     ```
   - Click **Next**.

6. **Review and Deploy**:
   - Review the deployment details and click **Save and deploy**.
   - Amplify will provision resources, pull the code from `main`, and publish it across Amazon CloudFront global edge points.
   - Once completed (typically under 1 minute), you will receive a public HTTPS URL (e.g., `https://main.xxxxxx.amplifyapp.com`).
   - Any future commits pushed to the `main` branch will automatically trigger redeployments.

---

### Method 2: Manual Drag & Drop Deployment via Amplify Console

If you want an instant deployment without connecting Git:
1. Open **AWS Amplify Console** -> click **Deploy without Git provider**.
2. Give your app a name (e.g., `hostel-mess-feedback`).
3. Select your environment name (e.g., `prod`).
4. Select **Drag and drop** and upload a `.zip` file containing `index.html` (or drop the folder directly).
5. Click **Save and deploy**. Your app will be live immediately.

---

## 📋 Features Checklist

- [x] Complete single-file app (`index.html`) with HTML, CSS, and JS
- [x] Dark responsive design with modern aesthetic and smooth interactions
- [x] Meal selector: Breakfast, Lunch, Dinner
- [x] 1-to-5 star rating selector with live visual feedback
- [x] Required feedback comment with 300 character limit & live counter
- [x] Optional name input with "Anonymous" fallback
- [x] Feedback feed displayed in newest-first order
- [x] Per-item meal badge, star display, comment, author name, and timestamp
- [x] Real-time statistical metrics:
  - Total entries count
  - Overall average rating
  - Breakfast feedback count
  - Lunch feedback count
  - Dinner feedback count
- [x] Filter feed dynamically by meal category (All, Breakfast, Lunch, Dinner)
- [x] Persistent browser `localStorage` integration
- [x] Clear all entries button protected by a confirmation prompt
- [x] Clean code with zero comments as specified
