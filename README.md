# 🤖 AI Report Summarizer API

A simple and practical **AI-powered text summarization API** built with ASP.NET Core.
This project demonstrates how to integrate LLM APIs into real-world applications like ERP systems.

---

## 🚀 Features

* Summarize large text into concise output
* Uses LLM API for intelligent summarization
* Clean architecture (Controller → Service → Infrastructure)
* Easy to integrate into existing systems (ERP, reporting tools)

---

## 🛠️ Tech Stack

* ASP.NET Core Web API (.NET 8)
* C#
* OpenAI API (Chat Completion)
* HttpClient

---

## 📂 Project Structure

```id="k8h5s2"
AiSummarizer/
│
├── Controllers/
│     └── SummaryController.cs
│
├── Services/
│     └── AIService.cs
│
├── Models/
│     ├── SummaryRequest.cs
│     └── SummaryResponse.cs
│
├── Prompts/
│     └── PromptTemplates.cs
│
└── Infrastructure/
      └── OpenAIClient.cs
```

---

## ⚙️ How It Works

1. User sends a large text input
2. System prepares a prompt for summarization
3. LLM processes the text
4. Returns a short and structured summary

---

## 📥 Sample Request

POST `/api/summary`

```json id="z0w8pr"
{
  "text": "Fabric booking is a critical process in ERP where multiple orders..."
}
```

---

## 📤 Sample Response

```json id="z6yqfh"
{
  "summary": "Fabric booking is an essential ERP process involving order-wise fabric allocation..."
}
```

---

## 🧪 Running the Project

1. Clone the repository

2. Add your API key in `appsettings.json`:

```json id="q2m1c8"
"OpenAI": {
  "ApiKey": "YOUR_API_KEY",
  "Model": "gpt-4o-mini"
}
```

3. Run the project

```bash id="xq8f9m"
dotnet run
```

---

## 💡 Use Cases

* ERP report summarization
* Order / production summary
* Log or audit summary
* Email / document summarization

---

## 🔍 Future Improvements

* Add structured JSON output
* Add multiple summarization styles (short, detailed, bullet points)
* Add file upload (PDF, Excel)
* Integrate with database

---

## 👨‍💻 Author

**Md. Rana Miah**
Software Engineer (.NET)
rana.eng.2012@gmail.com

---

## ⭐ Note

This project focuses on **practical AI integration in .NET applications**.
It demonstrates how LLM APIs can be used to enhance business systems like ERP.
