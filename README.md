# Physics Teacher AI Assistant
### مساعد ذكي لإدارة التواصل مع الطلاب ومتابعة الاشتراكات باستخدام الذكاء الاصطناعي

نظام ذكي يعتمد على **AI Agents وWorkflow Automation** لمساعدة مدرس الفيزياء على إدارة التواصل مع الطلاب، والرد على استفساراتهم، وفهم نواياهم، وتصنيف حالتهم الدراسية، ومتابعة الاشتراكات بشكل تلقائي من خلال Telegram.

تم تطوير المشروع لمدرس فيزياء يدرّس لطلاب الصف الثالث الثانوي في مصر، بهدف تقليل المهام الإدارية المتكررة وتحويل المحادثات اليومية مع الطلاب إلى بيانات منظمة ومعلومات تساعد المدرس على اتخاذ القرارات.

---

## 📌 1. نظرة عامة على المشروع (Project Overview)

عادةً ما يتعامل المدرس مع عدد كبير من الرسائل اليومية التي تتضمن:
- الاستفسار عن أسعار الاشتراكات.
- السؤال عن مواعيد ومجموعات الحصص.
- الاستفسار عن طرق الدفع.
- تأكيد الاشتراك أو إبداء الرغبة في الانضمام.
- طلب المساعدة أو الاستفسار عن تفاصيل الكورس.

بدلاً من أن يضطر المدرس إلى الرد على كل رسالة ومتابعة حالة كل طالب بشكل يدوي، يقوم المساعد الذكي بتنفيذ هذه المهام تلقائياً.

**الفكرة الأساسية للمشروع: Conversation-to-Decision Intelligence**

أي تحويل المحادثات العادية غير المنظمة إلى بيانات واضحة وتصنيفات وقرارات قابلة للاستخدام.

وهو ما يجعل المشروع مختلفاً عن Chatbots التقليدية التي تعتمد على أوامر ثابتة وردود محددة مسبقاً.

---

## ✨ 2. أهم مميزات المشروع (Key Features)

### أولاً: التواصل الذكي مع الطلاب (Intelligent Communication)

- استقبال رسائل الطلاب من خلال Telegram.
- فهم الأسئلة المكتوبة باللغة العربية واللهجة المصرية.
- الرد على استفسارات الطلاب المتعلقة بالأسعار والمجموعات والمواعيد والدفع.
- استخدام سياق المحادثة السابقة لفهم الرسائل الجديدة.
- تقديم ردود طبيعية بدلاً من الاعتماد على رسائل ثابتة.

### ثانياً: تصنيف الطلاب باستخدام الذكاء الاصطناعي (AI-Powered Student Classification)

يقوم AI Agent بتحليل المحادثات وفهم نية الطالب، ثم تحديد حالته تلقائياً وفقاً لأربع حالات:

| الحالة | معناها |
|---|---|
| `subscribed` | الطالب مشترك بالفعل وتم التحقق من اشتراكه. |
| `interested` | الطالب مهتم بالاشتراك ولكنه لم يؤكد اشتراكه بعد. |
| `not_continuing` | الطالب لا يرغب في الاستمرار. |
| `undecided` | الطالب لم يحدد قراره بعد أو يحتاج إلى متابعة. |

يقوم النظام بإنتاج بيانات منظمة تحتوي على:

- `reply`: الرد الذي سيتم إرساله للطالب.
- `status`: حالة الطالب الحالية.
- `reason`: السبب الذي استند إليه الذكاء الاصطناعي في تحديد الحالة.

بعد ذلك يتم تحديث بيانات الطالب تلقائياً داخل Google Sheets.

### ثالثاً: متابعة المحادثات بواسطة المدرس (Teacher Monitoring)

من أهم مميزات المشروع إمكانية متابعة المدرس للمحادثات من خلال أمر إداري مخصص:

`/monitor5`

عند استخدام هذا الأمر، يقوم النظام بعرض أحدث خمس محادثات مختلفة مع الطلاب، وليس مجرد آخر خمس رسائل.

ويستطيع المدرس الاطلاع على:

- اسم الطالب وسجل المحادثة.
- آخر سؤال أو مشكلة طرحها الطالب.
- رد المساعد الذكي.
- حالة اشتراك الطالب.
- سبب تصنيف الطالب بهذه الحالة.
- الحالات التي تحتاج إلى تدخل المدرس بشكل شخصي.

تساعد هذه الميزة المدرس على متابعة تفاعل الطلاب، ومراجعة جودة ردود الذكاء الاصطناعي، ومعرفة الطلاب المهتمين بالاشتراك.

### رابعاً: الذاكرة وفهم سياق المحادثات (Conversational Memory)

لا يتعامل النظام مع كل رسالة باعتبارها محادثة جديدة، بل يحتفظ بسياق منفصل لكل طالب.

على سبيل المثال:

إذا سأل الطالب عن سعر الاشتراك، ثم أرسل رسالة أخرى مثل "تمام، هشترك"، يستطيع المساعد فهم أن الرسالة الجديدة مرتبطة بالسؤال السابق.

ويتحقق ذلك من خلال:

- استخدام Simple Memory.
- تخصيص ذاكرة مستقلة لكل طالب.
- استخدام Telegram `chat_id` للتمييز بين المحادثات.
- تحليل



# Physics Teacher AI Assistant
### AI-Powered Student Communication, Subscription Management & Intelligent Monitoring

An AI-powered Telegram assistant that automates student communication, understands conversational intent, tracks subscription statuses, and provides teachers with actionable insights through AI Agents and workflow automation.

Built using **n8n, Google Gemini, Telegram Bot API, Google Sheets, and AI Agent Memory**, the system transforms everyday student conversations into structured information and automated administrative actions.

---

## 🚀 Project Overview

Managing hundreds of student conversations, subscription inquiries, payment confirmations, and course-related questions can become time-consuming for teachers.

This project addresses that challenge by introducing an intelligent AI assistant designed for a physics teacher teaching 3rd Secondary students in Egypt.

Unlike traditional rule-based chatbots that depend on predefined commands and fixed responses, this assistant understands natural-language conversations, maintains contextual memory, identifies student intentions, and updates student records automatically.

**Core Concept: Conversation-to-Decision Intelligence**

Transforming unstructured student conversations into structured data, meaningful classifications, and actionable insights for the teacher.

## ✨ Key Features

### 1. Intelligent Student Communication
- Understands and responds to natural-language messages in Egyptian Arabic.
- Answers questions about course prices, schedules, groups, payments, and enrollment.
- Uses conversation context to generate relevant and personalized responses.
- Maintains consistent communication using predefined teacher and course information.

### 2. AI-Powered Student Classification
Automatically analyzes student conversations and classifies their subscription intentions into four categories:

| Status | Description |
|---|---|
| `subscribed` | Student has a verified subscription. |
| `interested` | Student is interested in joining the course. |
| `not_continuing` | Student does not intend to continue. |
| `undecided` | Student's intention is unclear or requires follow-up. |

The AI Agent generates structured output containing:
- `reply`: The response sent to the student.
- `status`: The student's current classification.
- `reason`: The reasoning behind the classification.

Student records are updated automatically in Google Sheets using the Telegram `chat_id` as a unique identifier.

### 3. Teacher Monitoring Dashboard Through Telegram

An administrator-only `/monitor5` command allows the teacher to review the five most recent distinct student conversations.

Instead of retrieving only five individual messages, the system retrieves the latest five student conversations from the message history.

For each conversation, the teacher can review:
- Student name and conversation history.
- Latest student question or concern.
- AI-generated response.
- Current subscription status and classification reason.
- Cases that may require human intervention.

This feature helps the teacher monitor student engagement, evaluate AI responses, identify potential enrollment opportunities, and understand student concerns.

### 4. Context-Aware AI Agent Memory
- Maintains independent conversation contexts for individual students.
- Uses Telegram `chat_id` to separate student sessions.
- Understands ambiguous messages based on previous interactions.
- Supports contextual follow-ups rather than treating every message independently.

### 5. Automated Subscription Tracking
- Maintains structured student information in Google Sheets.
- Tracks subscription status and relevant conversation updates.
- Updates existing student records instead of creating duplicates.
- Distinguishes between claimed payments and verified subscriptions.
- Supports follow-up and reminder cancellation.

### 6. Reliability, Security & Edge-Case Handling

The workflow incorporates safeguards for real-world conversational scenarios:

| Scenario | System Behavior |
|---|---|
| Unverified payment | Does not automatically confirm subscription. |
| Ambiguous response | Uses conversation context to interpret intent. |
| Repeated messages | Updates existing records using `chat_id`. |
| Unknown questions | Avoids inventing information and escalates to the teacher. |
| Unauthorized admin commands | Restricts administrative operations to the authorized teacher. |
| Student data privacy | Prevents students from accessing other students' records. |
| Follow-up cancellation | Respects student requests to stop reminders. |
| AI/API failures | Uses safe fallback handling and error logging. |

---

## 🏗️ System Architecture

The project connects multiple services through n8n workflows to create an integrated AI-powered automation system.

### Technology Stack

| Technology | Purpose |
|---|---|
| **n8n Cloud** | Workflow orchestration and automation. |
| **Google Gemini** | Natural-language understanding, intent classification, and response generation. |
| **Telegram Bot API** | Student and teacher communication interface. |
| **Google Sheets** | Student database, subscription tracking, and conversation history. |
| **Simple Memory** | Context-aware conversations with isolated student sessions. |
| **AI Agents** | Intelligent decision-making and structured information extraction. |

### Conversation Workflow

1. A student sends a message through Telegram.
2. Telegram triggers the n8n workflow.
3. The AI Agent retrieves the student's conversation context.
4. Google Gemini interprets the message and identifies the student's intention.
5. The agent generates a contextual response and structured classification.
6. Google Sheets is updated with the latest student information.
7. The assistant sends the response back through Telegram.
8. The teacher can use administrative commands to monitor conversations and student statuses.

---

## 🧠 AI Engineering & Technical Concepts

This project demonstrates practical implementation of:

- AI Agent development and workflow orchestration.
- Prompt engineering and system instruction design.
- Natural-language understanding (NLU).
- Intent recognition and classification.
- Structured AI outputs and data extraction.
- Context management and conversational memory.
- API integration and event-driven automation.
- Database operations and record management.
- Human-in-the-loop decision-making.
- Error handling and edge-case management.
- Access control and student data privacy.

---

## 💡 Technology & Design Decisions

**Why Google Gemini?**

Selected for its natural-language understanding, structured output capabilities, and availability of a free API tier suitable for an educational prototype.

**Why Google Sheets?**

Provides a lightweight, accessible database alternative that allows the teacher to inspect, manage, and audit student records without requiring additional database infrastructure.

**Why n8n?**

Provides visual workflow orchestration, connecting APIs, AI Agents, memory, and data storage into an integrated automation system.

**Why Telegram?**

Offers an accessible communication platform where students and teachers can interact with the assistant through a familiar messaging interface.

---

## 📊 Project Impact

The system demonstrates how AI Agents can transform repetitive educational administration into intelligent, automated workflows.

Key benefits include:

- Reducing repetitive student communication and administrative workload.
- Automating student intention classification and subscription tracking.
- Organizing student information and conversation history.
- Improving visibility into student engagement and enrollment progress.
- Helping teachers identify conversations requiring personal attention.
- Supporting human-supervised decisions instead of blindly trusting AI-generated classifications.

---

## ⚙️ Implementation Constraints

The project was designed around free-tier services for educational use.

- No additional paid database infrastructure.
- No separate paid AI API dependency.
- Uses Google Gemini's available free API tier.
- Uses Google Sheets as the data storage layer.
- Uses n8n Cloud for workflow orchestration.

**Note:** Free-tier quotas, service availability, execution limits, and data privacy considerations apply. Production deployment would require additional security, scalability, monitoring, and data protection measures.

---

## 👨‍💻 Skills Demonstrated

`Python` · `AI Agents` · `Generative AI` · `Prompt Engineering` · `n8n` · `Google Gemini` · `Telegram Bot API` · `Google Sheets API` · `REST APIs` · `Workflow Automation` · `Structured Data Extraction` · `Conversational Memory` · `System Integration`

---

## 🎯 Project Objective

To demonstrate the practical application of AI Agents and automation in solving real-world educational administration problems by connecting conversational AI, contextual memory, structured data, and automated workflows into one intelligent system.
