# 🌐 Portfolio Website – AWS S3 Static Deployment
Personal portfolio website hosted on AWS S3 using static website hosting.

Click Here To Run this Project 👉http://rahul-lengare-portfolio.s3-website-us-east-1.amazonaws.com/ 👈


## 📌 Introduction

This project showcases my **personal portfolio website** deployed using **AWS S3 Static Website Hosting**. The goal of this project is to demonstrate how a frontend-only website can be deployed to the cloud in a **simple, scalable, and cost-effective** way using AWS.

---

## 📖 About the Project

The portfolio website is a static frontend application that highlights:
- Personal information
- Skills and technologies
- Projects and experience
- Contact details

The site is hosted entirely on **Amazon S3**, with no backend or server required. This makes the deployment fast, reliable, and ideal for personal portfolios.

---

## 🛠️ Technologies Used

- **HTML5** – Markup structure
- **CSS3** – Styling and layout
- **JavaScript** – Interactivity
- **Amazon S3** – Static website hosting
- **AWS IAM** – Access and permissions

---

## 🚀 Deployment Steps

### 🚀 Step 1: Prepare the Project

Ensure your project contains the following files:

```
project-folder/
├── index.html
├── style.css
└── script.js
```

The entry file **must be `index.html`**.

---

### ☁️ Step 2: Create an AWS S3 Bucket

1. Open the **AWS S3 Console**
2. Click **Create bucket**
3. Enter a **globally unique bucket name**
4. Choose a region
5. Uncheck **Block all public access**
6. Create the bucket

---

### 🌐 Step 3: Enable Static Website Hosting

1. Open the bucket
2. Go to **Properties**
3. Scroll to **Static website hosting**
4. Enable it
5. Set **Index document** to:

```
index.html
```

6. Save changes

---

### 🔓 Step 4: Make the Bucket Public

Go to **Permissions → Bucket policy** and add the following policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
```

🔴 Replace `YOUR_BUCKET_NAME` with your actual bucket name.

---

### 📤 Step 5: Upload Website Files

1. Open your S3 bucket
2. Click **Upload**
3. Upload:
   - `index.html`
   - CSS, JS, and asset folders
4. Click **Upload**

⚠️ Do **NOT** upload a parent folder—upload files directly.

---

## 🌍 Access the Website

1. Go to **Properties → Static website hosting**
2. Open the **Bucket website endpoint**

Your portfolio website is now live on AWS S3 🎉


---

## 🎉 Deployment Complete

Your **portfolio website** is successfully deployed using **AWS S3 Static Website Hosting**.

Click Here To Run this Project 👉http://rahul-lengare-portfolio.s3-website-us-east-1.amazonaws.com/ 👈

