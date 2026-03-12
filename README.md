📧 AI Email Reply Generator

An AI-powered email assistant that automatically generates professional replies to emails using Spring Boot, Spring AI, and a Chrome Extension. The system analyzes incoming email content and produces context-aware responses to help users respond faster and improve productivity.

🚀 Features

🤖 AI-generated email replies

📬 Works directly inside Gmail using a Chrome Extension

⚡ Fast Spring Boot REST API

🧠 Uses AI models to generate contextual responses

🎯 Multiple reply tones (Professional, Friendly, Formal, etc.)

🔗 Seamless integration between frontend extension and backend service

🏗️ Project Architecture
Gmail Email
     ↓
Chrome Extension
     ↓
Spring Boot REST API
     ↓
AI Model (Spring AI / Gemini / OpenAI)
     ↓
Generated Email Reply
     ↓
Displayed in Gmail Compose Box
🛠️ Tech Stack
Frontend

Chrome Extension

JavaScript

HTML

CSS

Backend

Java

Spring Boot

Spring AI

REST API

AI Integration

Gemini API / OpenAI API

Spring AI Framework

📂 Project Structure
email-reply-generator
│
├── email-writer-react        # React frontend (optional UI)
├── email-writer-ext          # Chrome extension
├── email-writer-sb           # Spring Boot backend
│
└── README.md
⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/Ganeshsalgar/Email-Reply-Generator.git
cd Email-Reply-Generator
2️⃣ Run Spring Boot Backend

Navigate to backend folder:

cd email-writer-sb

Run the application:

./mvnw spring-boot:run

Backend will start at:

http://localhost:8080
3️⃣ Load Chrome Extension

Open Google Chrome

Go to:

chrome://extensions

Enable Developer Mode

Click Load unpacked

Select folder:

email-writer-ext

The extension will now appear in Chrome.

🧪 How It Works

Open Gmail

Open an email

Click Generate Reply

The extension sends the email content to the Spring Boot API

The AI model generates a response

The reply appears automatically in the compose box

📸 Demo

Example Generated Reply:

Subject: Re: Meeting Schedule

Hi John,

Thank you for your email. I’m available for the meeting on Thursday at 3 PM.
Please let me know if that works for you.

Best regards,
Ganesh
🎯 Use Cases

Faster email responses

Professional email writing

Productivity enhancement

AI-powered workflow automation

🔮 Future Improvements

Gmail OAuth integration

Multiple AI model support

Email tone customization

Reply suggestions history

AI summarization of long emails

👨‍💻 Author

Ganesh Birmal Salgar

GitHub: https://github.com/Ganeshsalgar

LinkedIn: https://www.linkedin.com/in/ganesh-salgar-267148277/
