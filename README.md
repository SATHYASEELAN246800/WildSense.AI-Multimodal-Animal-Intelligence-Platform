
---

# 🐾 **WildSense.AI — Multimodal Animal Health, Behavior & Recognition Platform**

An advanced, AI-powered wildlife intelligence ecosystem built using **Base44**.
WildSense.AI recognizes animals, detects diseases, interprets behaviors, analyzes sounds, and provides conservation insights — all with computer vision, NLP, audio AI, and a multimodal chatbot.

---

## 🌍 **Live Links**

### 🚀 **Deployed App:**

[https://wild-senseai-926dd2b8.base44.app](https://wild-senseai-926dd2b8.base44.app)

### 🛠️ **Workspace (Base44 Builder):**

[https://app.base44.com/apps/690228e5e51f2be7926dd2b8/editor/preview/home](https://app.base44.com/apps/690228e5e51f2be7926dd2b8/editor/preview/home)

---

## 📌 **Overview**

WildSense.AI is a full-scale, AI-driven platform designed for animal species detection, disease prediction, behavior understanding, conservation learning, and community wildlife engagement.

It merges **Computer Vision + NLP + Audio Intelligence + Behavioral AI** into one powerful product.

---

## 🎯 **Core Features**

### 🐾 **1. Animal Species Recognition**

* Upload image or use webcam
* Detect species with confidence score
* Habitat + conservation info panel
* Uses Hugging Face model:

  * `shaktibiplab/Animal-Classification`

### 🦠 **2. Disease Detection (Multimodal)**

* Upload sick animal image
* Severity level + treatment suggestions
* Follow-up recommendations
* Model:

  * `aniketmaurya/animal-disease-classifier`

### 🎥 **3. Behavior Analysis**

* Detect aggression, fear, resting, play, hunting, distress
* Emotional state & urgency scoring
* Model:

  * `aaraki/animal-behavior-detection`

### 🤖 **4. Multimodal AI Chatbot**

Powered by **microsoft/Phi-3-vision**, supports:

* Image understanding
* Text-based diagnosis
* Voice queries
* Behavior interpretation
* Habitat details
* Conservation advice

Model endpoints:

* `microsoft/Phi-3-vision`
* Speech-to-text: `openai/whisper-large-v3`
* Summaries: `facebook/bart-large-cnn`

### 📊 **5. Analytics Dashboard**

* Species distribution
* Disease frequency
* Behavior timelines
* Conservation alerts

### 🌿 **6. Learning Hub**

* Wildlife facts
* Ecosystem lessons
* Videos + assessments
* Badge system
* Progress tracking

### 🐾 **7. Community Hub**

* Post animal images
* AI auto-tags species
* AI auto-writes captions
* Comments + discussions

---

## 🗂️ **App Structure**

```
/home
/health
   /species-recognition
   /disease-detection
   /behavior-analysis
/chat
   /wild-chatbot
/community
   /feed
   /post-card
/profile
   /timeline
   /animals
   /health
   /reminders
/learn
   /education-modules
/entities
   Animal
   DiseaseRecord
   BehaviourRecord
   CommunityPost
   Badge
   ChatLog
   Reminder
```

---

## 🧠 **AI Models Used**

| Feature               | Model                                  |
| --------------------- | -------------------------------------- |
| Animal classification | shaktibiplab/Animal-Classification     |
| Disease detection     | aniketmaurya/animal-disease-classifier |
| Behavior detection    | aaraki/animal-behavior-detection       |
| Multimodal Chatbot    | microsoft/Phi-3-vision                 |
| Speech-to-text        | openai/whisper-large-v3                |
| Summarization         | facebook/bart-large-cnn                |
| Translation           | Helsinki-NLP opus MT                   |

---

## 📷 **Screenshots**

*Add your screenshots here after capturing from Base44 deployment.*

```
/assets/home.png
/assets/species.png
/assets/disease.png
/assets/behavior.png
/assets/chatbot.png
/assets/dashboard.png
```

---

## ⚙️ **Tech Stack**

* **Base44 (Full App Builder)**
* **AI Integration via Hugging Face Inference APIs**
* **Webcam + Image Upload + Voice Input**
* **Charts, Maps, and Animations**
* **Responsive Web Design**

---

## 🧪 **How to Use**

1. Open **Health Hub**
2. Upload an animal image → Get species or disease
3. Use Behavior Analysis for emotional + behavioral insights
4. Open Chatbot → Ask questions
5. Browse Dashboard for analytics
6. Explore Learning Hub for wildlife knowledge
7. Join the Community feed
8. Check Profile → Health timeline + reminders

---

## 🔮 **Roadmap**

* Real-time behavior from video
* IoT sensor integration
* AR animal visualization
* Real-time geo-mapping of threats
* Advanced veterinary expert mode
* Offline mode for rural usage

---

## 🧑‍💻 **Author**

**Sathya Seelan**
AI Engineer • Full Stack Developer • Wildlife-Tech Innovator

---
