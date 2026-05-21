# Class Notes: AI, Robotics & Prompt Engineering

**Audience:** Working Professionals / Beginners
**Sessions:** 2 × 1 Hour
**Prepared by:** Evolve Robotics India

> 📌 These notes are designed for use during class and can be shared with participants after the session.

---

# SESSION 1: Introduction to AI & Robotics

---

## Topic 1: What is Artificial Intelligence?

Artificial Intelligence, commonly known as AI, refers to the ability of a computer or machine to perform tasks that would normally require human intelligence. These tasks include understanding language, recognising images, making decisions, solving problems, and learning from experience.

It is important to understand that AI does not mean a machine that thinks exactly like a human. Instead, it means a machine that has been designed and trained to mimic certain aspects of human thinking — particularly pattern recognition and decision-making based on data.

### The Three Levels of AI

![Types of AI](./TypesOfAi.png)

**Narrow AI (Weak AI)** is the only form of AI that exists today. It is designed to perform specific tasks very well. Examples include an automated essay grader, a recommendation engine for learning resources, an automated attendance system, and even advanced **Generative AI (Gen AI)** tools like ChatGPT. While Gen AI is incredibly capable at generating text, code, or images, it is still considered Narrow AI because it lacks human-level consciousness or true reasoning outside its training.

**General AI (Strong AI)** refers to a machine that can perform any intellectual task that a human can. This level of AI does not yet exist, but it is what many researchers are working towards. A general AI could switch between writing a lesson plan, diagnosing a student's learning difficulty, and managing school logistics without needing separate training for each.

**Super AI** is a theoretical concept where a machine surpasses human intelligence in every domain. This remains a topic of research and philosophical debate.

### How is AI Different from Traditional Programming?

In traditional programming, a developer writes explicit rules that the computer follows. For example, "if the temperature is above 25°C, turn on the fan." The computer follows this rule exactly, every time.

In AI, instead of writing rules, we feed the system a large amount of data and allow it to figure out the rules on its own. For example, instead of defining what a correctly solved math problem looks like with rigid rules, we show the AI thousands of graded math problems, and it learns the patterns of correct and incorrect answers by itself. This ability to learn from data is what makes AI powerful and flexible.

### AI in Everyday Life

AI is already deeply embedded in the tools we use every day. When a learning management system suggests the next topic to study, it is using AI to analyse a student's past performance. When an automated attendance system marks a student present, AI is comparing their face against a stored model. When a teacher uses a tool to check for plagiarism or grammar, AI is predicting text patterns. Most people interact with AI dozens of times a day without realising it.

---

## Topic 2: What is a Robot?

A robot is a machine that can sense its environment, process information, make decisions, and perform physical actions. In simple terms, every robot operates on three fundamental steps: **Sense → Think → Act**.

![Sense Think Act](./SenseThinkAct.png)

**Sense** means the robot gathers information from the world around it using sensors. A camera captures images, an ultrasonic sensor measures distance, a temperature sensor reads heat levels, and a GPS module tracks location.

**Think** means the robot processes the data it has collected and decides what to do next. This is where the controller — often a microcontroller or a computer — runs a program or a trained AI model to make a decision.

**Act** means the robot carries out the decision physically using actuators. Actuators are devices that create movement or other physical outputs — motors turn wheels, servo motors rotate arms, pumps release water, and speakers produce sound.

### Types of Robots

**Industrial robots** are found in manufacturing environments. They perform repetitive tasks like welding, painting, and assembling with high speed and precision. Tesla's car factory, for example, uses hundreds of robotic arms working alongside human workers.

**Agricultural robots** are designed to work in farming environments. They can monitor crop health using cameras and sensors, spray fertilisers in precise quantities, and detect diseases in plants using image recognition.

**Medical robots** assist surgeons in performing complex procedures. The da Vinci Surgical System, for example, allows a surgeon to control robotic arms with extreme precision during minimally invasive surgeries.

**Service robots** interact with people in everyday environments. Roomba vacuum cleaners navigate a room autonomously, avoiding obstacles and cleaning efficiently. Hotel robots deliver food and luggage to rooms.

**Autonomous vehicles** such as self-driving cars are one of the most advanced examples of AI-powered robotics. They use cameras, LiDAR, radar, and GPS together with deep learning models to navigate roads without human input.

### What Makes a Robot Intelligent?

A robot becomes intelligent when it can adapt its behaviour based on what it senses, rather than simply executing a pre-written sequence of steps. A traditional automated grading scanner only reads perfectly filled bubbles on an OMR sheet. An intelligent AI grader equipped with computer vision can read messy handwriting and award partial marks for a math problem it has never seen before. The difference is adaptability — the ability to handle new situations.

---

## Topic 3: How AI Works Inside a Robot

### Sensors — The Robot's Senses

Sensors are the inputs that allow a robot to perceive the world. Each sensor captures a specific type of information and converts it into electrical signals that the controller can process.

A **camera** is one of the most important sensors in modern robotics. It captures visual information about the environment — colours, shapes, distances, and movement. Combined with AI, cameras allow robots to identify objects, read text, detect faces, and track moving targets.

An **ultrasonic sensor** emits a sound wave and measures how long it takes to bounce back from a surface. This gives the robot an accurate measurement of distance to nearby objects, which is essential for obstacle avoidance.

An **infrared (IR) sensor** detects infrared light and is commonly used in line-following robots and proximity detection. When a robot needs to follow a black line on a white surface, IR sensors detect the contrast and guide the robot accordingly.

A **DHT11 sensor** measures temperature and humidity from the surrounding environment. In a smart classroom, this data helps adjust the air conditioning or ventilation to keep students comfortable and focused.

**LiDAR (Light Detection and Ranging)** uses laser pulses to create a detailed 3D map of the surroundings. It is used in self-driving cars and high-precision drones to navigate complex environments.

### Machine Learning — How Robots Learn

![Machine Learning Life Cycle](./MLLifeCycle.png)

Machine learning is the branch of AI that enables systems to learn from data rather than being explicitly programmed. In the context of robotics, machine learning allows a robot to improve its performance over time by analysing past experiences.

The process begins with **data collection**. A large number of labelled examples are gathered — for instance, thousands of examples of well-written essays and poorly-written essays, each labelled with the correct grade.

Next comes **model training**. The labelled data is fed into a machine learning algorithm, which adjusts its internal parameters to correctly map inputs (images) to outputs (labels). This is done repeatedly over thousands of iterations until the model reaches a satisfactory level of accuracy.

Once trained, the model enters the **inference** phase. When the robot encounters a new, unseen image, it passes it through the trained model, which predicts the correct label. This prediction happens in milliseconds.

A helpful analogy is teaching a student to identify geometric shapes using flashcards. You show the student a card with a picture and say "this is a triangle." After seeing enough examples, the student can identify a triangle in a real-world situation even if they have never seen that specific triangle before. Machine learning works the same way.

### Computer Vision — How Robots See

Computer vision is the field that enables machines to interpret and understand visual information from the world. When a camera captures an image, the computer sees it as a grid of pixels, each with a numerical colour value. Computer vision algorithms analyse these numbers to detect patterns, edges, objects, and movement.

One of the most widely used tools in computer vision today is **YOLO (You Only Look Once)**, a real-time object detection model. YOLO can identify multiple objects in an image simultaneously and draw bounding boxes around them, all within milliseconds. In an automated proctoring system, YOLO can be trained to detect unauthorized objects like mobile phones on a student's desk directly from a live webcam feed.

**OpenCV** is an open-source library that provides hundreds of tools for processing images and video in real time. It allows developers to perform operations like colour filtering, edge detection, object tracking, and camera calibration using Python or C++.

Colour detection is one of the simplest and most practical computer vision techniques for beginners. By converting an image from RGB colour space to HSV (Hue, Saturation, Value), it becomes much easier to isolate specific colours regardless of lighting variations. A student-built robotics project can be programmed to sort colored blocks or follow a colored line on the floor purely based on colour.

### Neural Networks — The Brain of AI

A neural network is a mathematical model loosely inspired by the human brain. It consists of layers of interconnected nodes (called neurons), where each node performs a simple mathematical operation on the data it receives and passes the result to the next layer.

The first layer, called the **input layer**, receives the raw data — for example, the pixel values of an image. The final layer, called the **output layer**, produces the result — for example, the label "infected" or "healthy." The layers in between are called **hidden layers**, and they progressively extract more complex features from the data. Early layers might detect simple edges and colours, while deeper layers might recognise complex shapes and textures.

Training a neural network involves adjusting the connection strengths (called weights) between neurons so that the network produces correct outputs for a given set of inputs. This is done using a process called **backpropagation**, where the network's errors are fed back through the layers to update the weights gradually.

For a beginner, the most important thing to understand about neural networks is not the mathematics, but the concept: a neural network learns representations of data by processing many examples, and once trained, it can make accurate predictions on new data it has never seen before.

---

## Topic 4: AI and Robotics in India — Opportunities

India is witnessing rapid growth in robotics and AI adoption across multiple sectors. In education, schools and universities are adopting AI for personalized learning platforms, automated administrative tasks, and virtual tutoring. In campus management, AI-assisted tools are optimizing resource allocation and enhancing campus security with smart surveillance and access control.

For working professionals looking to enter this field, the recommended learning path is as follows. Start with **Python**, which is the primary language for AI and robotics development. Then learn **OpenCV** for computer vision and **machine learning fundamentals** using libraries like Scikit-learn and TensorFlow. From there, move into embedded systems with platforms like **Arduino and Raspberry Pi**, and eventually explore **ROS (Robot Operating System)**, the industry-standard framework for building robotic systems.

The key roles in demand in this space include robotics engineer, machine learning engineer, computer vision engineer, embedded systems developer, and AI product developer. The combination of hardware and software skills makes robotics professionals particularly valuable in the current job market.

---

## Session 1 — Key Takeaways

- Artificial Intelligence is the ability of machines to learn from data and make decisions without being explicitly programmed for every situation.
- A robot operates on the three-step cycle of Sense, Think, and Act. The AI resides in the "Think" step.
- Sensors give robots the ability to perceive the environment. Actuators allow them to respond physically.
- Machine learning enables robots to improve through experience. Computer vision enables them to interpret visual data.
- Neural networks are the core architecture behind most modern AI systems, learning from large volumes of labelled examples.
- India presents growing opportunities in robotics across agriculture, manufacturing, healthcare, and services.

---
---

# SESSION 2: AI Tools & Prompt Engineering

---

## Topic 1: What Are Large Language Models?

A Large Language Model (LLM) is a type of artificial intelligence that has been trained on an enormous quantity of text data — books, websites, research papers, code, and conversations — to understand and generate human language. When you type a message to ChatGPT, Claude, or Gemini, the model reads your text and predicts the most useful, contextually appropriate response, one word (or token) at a time.

It is important to understand what LLMs are and what they are not. They are not databases that look up facts from a fixed list of stored answers. They are not search engines that retrieve web pages. They are generative systems that produce new text based on patterns learned during training. This is why they can write essays, debug code, and explain complex topics — but it is also why they can sometimes produce responses that sound confident but are factually incorrect. This is called **hallucination**, and it is a known limitation of all current LLMs.

The practical implication is that LLMs are powerful assistants but not perfect authorities. Use them to draft, brainstorm, analyse, and summarise — but always verify critical facts from authoritative sources before acting on them.

### The Big Three — ChatGPT, Claude, and Gemini

**ChatGPT**, developed by OpenAI, is the most widely recognised AI assistant in the world. It is highly capable across a broad range of tasks including writing, coding, summarisation, translation, and question answering. Its GPT-4o model can also process images, making it useful for tasks that involve visual input. ChatGPT is an excellent starting point for most professionals because of its intuitive interface and large community of users sharing tips and workflows.

**Claude**, developed by Anthropic, is particularly strong at handling long documents and nuanced reasoning tasks. It can process very large amounts of text in a single conversation — entire research papers, legal contracts, or codebases — and provide accurate summaries and analysis. Claude is known for producing writing that feels more natural and less formulaic than some other models. It is also designed with a strong emphasis on safety and avoiding harmful outputs.

**Gemini**, developed by Google, is deeply integrated with the Google ecosystem. If you work primarily with Gmail, Google Docs, Google Sheets, or Google Drive, Gemini offers the most seamless experience because it can directly read and write to these applications. Gemini also supports multimodal inputs, meaning it can process text, images, and even YouTube video links within the same conversation.

All three tools are available with free tiers that are sufficient for most beginner and intermediate use cases.

---

## Topic 2: Why Prompting Matters

A prompt is simply the instruction or question you give to an AI tool. The quality of the prompt you write directly determines the quality of the response you receive. This is not because the AI becomes smarter or less intelligent based on how you ask — the underlying model stays the same. It is because a well-written prompt gives the model the context, constraints, and direction it needs to produce a relevant and useful output.

Think of it this way: if you ask a highly skilled human consultant a vague question, you will get a vague answer. If you give that same consultant a clear brief with background information, objectives, tone requirements, and output format, you will get a much more useful result. AI tools work the same way.

Prompt engineering is the practice of designing and refining prompts to get the best possible outputs from AI models. It does not require programming knowledge. It is fundamentally a communication and critical thinking skill — one that professionals in every field can develop quickly with practice.

---

## Topic 3: The Anatomy of an Effective Prompt

![Prompt Engineering](./promptEngennering.png)

A well-structured prompt typically contains up to five components. You do not need all five for every task, but understanding each component helps you decide what to include.

**Role** tells the AI what kind of expert or persona to adopt. By assigning a role, you direct the model to draw on the vocabulary, reasoning style, and priorities associated with that expertise. For example, "You are an experienced marketing strategist" will produce a very different response than leaving the role undefined.

**Task** is the core instruction — what you want the AI to do. It should be a clear, specific action verb. Write, summarise, analyse, translate, debug, compare, generate, and explain are all effective task verbs.

**Context** provides the background information the AI needs to tailor its response. This includes who the audience is, what the purpose is, what the subject matter involves, and any relevant constraints or preferences. The more relevant context you provide, the more targeted the output will be.

**Format** tells the AI how you want the output structured. Without a format instruction, the AI will choose its own structure, which may not suit your needs. Specifying a table, a numbered list, a formal email, a JSON object, or a step-by-step guide ensures you receive output in the form you can immediately use.

**Constraint** sets the boundaries — word count, reading level, tone, things to include or exclude, and so on. Constraints prevent the AI from over-generating or going off in an unwanted direction.

A fully structured prompt combining all five elements might look like this:

> "You are an experienced high school science teacher. Write a formal email to parents informing them about an upcoming science fair. The audience is parents of 9th-grade students. Format it with a subject line, an opening paragraph explaining the event, three bullet points summarising key dates and rules, and a closing paragraph encouraging questions. Keep it under 200 words and maintain a warm but professional tone."

Comparing this to simply writing "Write an email about the science fair" illustrates why structure matters. Both prompts reach the same AI model — but the quality of the output is vastly different.

---

## Topic 4: Core Prompt Engineering Techniques

### Zero-Shot Prompting

Zero-shot prompting means giving the AI a task with no examples — you simply describe what you want and expect the model to deliver. This works well for tasks that are clearly defined and where the expected format is common enough that the model has encountered it during training.

For example: *"Summarise the following article in three sentences suitable for a non-technical audience: [paste article]."*

Zero-shot prompting is the fastest approach and works well for straightforward tasks. For more specialised or stylistically demanding outputs, other techniques produce better results.

### Few-Shot Prompting

Few-shot prompting involves giving the AI one or more examples of the kind of output you want before making your actual request. The examples act as a template that the model follows in terms of style, tone, structure, and level of detail.

This technique is particularly valuable when you have a specific brand voice, a particular document format, or a style that is difficult to describe in words. Rather than trying to explain the style abstractly, you simply show it.

For example, if you want lesson plan introductions in a specific tone for your school's curriculum, you would provide two or three existing introductions and then ask: *"Using the same tone and structure as the examples above, write an introduction for our new lesson on the solar system."*

### Chain of Thought Prompting

Chain of thought prompting asks the AI to reason through a problem step by step before arriving at a conclusion. This technique is especially effective for tasks involving logic, mathematics, planning, or multi-step analysis, because it reduces the chance of the model jumping to an incorrect conclusion.

You can activate this technique by simply adding phrases like "think through this step by step," "reason through each part before answering," or "show your working."

For example: *"A school bus has 40 seats. If 3 buses are full, 1 bus is half full, and 12 students are absent today, think through this step by step and calculate the total number of students enrolled."*

By asking the model to show its reasoning, you also make it easier to spot where the logic might have gone wrong, which makes the output much easier to verify and correct.

### Role Prompting

Role prompting assigns the AI a specific professional identity before giving it a task. This is one of the most consistently effective techniques because it anchors the model's vocabulary, reasoning approach, and level of detail to a specific domain.

For example, asking "Review this math test" will produce a generic response. Asking "You are a senior math teacher. Review this 8th-grade math test for clarity, difficulty level, and curriculum alignment, and explain each issue clearly" will produce a far more targeted and actionable review.

Role prompting is especially useful for getting feedback, generating expert-level explanations, simulating interviews, or producing content that needs to come from a specific point of view.

### Iterative Refinement

Iterative refinement means treating the AI as a collaborative partner rather than a one-shot answer machine. Instead of expecting a perfect output from the first prompt, you start with a reasonable prompt, evaluate the result, and then follow up with specific refinements.

Common refinement instructions include: "Make this more formal," "Shorten this to under 100 words," "Add a section on risks," "Rewrite the opening paragraph to be more engaging," or "Change the tone to be more empathetic."

This approach is how most experienced professionals use AI tools in real workflows. The first output is a draft. Your follow-up instructions shape it into the final product. The key mindset shift is to stop thinking of the AI as a tool that either works or doesn't, and start thinking of it as a collaborator that gets better the more clearly you direct it.

---

## Topic 5: Tool-Specific Tips for Professionals

### Getting More from ChatGPT

ChatGPT offers a feature called **Custom Instructions**, available in the settings menu, where you can tell the AI about yourself and how you want it to respond by default. For example, you can specify your profession, your preferred response length, and whether you want formal or casual language. This saves time because you do not need to repeat this context in every conversation.

When a ChatGPT response is cut short, simply type "Continue" or "Go on" and it will pick up from where it left off. When you want the AI to take a different approach entirely, type "Let's start over" rather than continuing to push in a direction that isn't working.

GPT-4o supports image input, which opens up practical use cases for professionals — you can paste a screenshot of an error message, a photograph of a circuit board, a chart from a report, or a handwritten note and ask questions about it directly.

### Getting More from Claude

Claude's most distinctive capability is its ability to handle very long inputs. While most AI tools have a limited context window, Claude can process entire documents — long reports, full codebases, dense research papers — in a single conversation. This makes it ideal for summarisation, analysis, and question-answering based on lengthy source material.

Claude's **Projects** feature allows you to create persistent workspaces where the AI retains context across multiple conversations. If you are working on a long-running project — developing a course curriculum, writing a technical report, building a codebase — you can set up a Project with relevant background documents and Claude will refer to that context in every conversation within the project.

### Getting More from Gemini

Gemini's primary advantage for professionals is its deep integration with Google Workspace. If you use Gmail, you can ask Gemini to draft, summarise, or respond to emails directly within the Gmail interface. In Google Docs, Gemini can help you write, reformat, and improve documents. In Google Sheets, it can generate formulas, analyse data, and even create charts based on plain-language instructions.

Gemini also accepts YouTube video links as input, which makes it useful for summarising video content, extracting key points from lectures or tutorials, and quickly understanding long-form video material without watching it in full.

---

## Topic 6: Responsible Use of AI Tools

While AI tools are powerful, it is important for professionals to use them responsibly and with awareness of their limitations.

**Always verify critical information.** LLMs can generate plausible-sounding but incorrect statements. For important decisions involving health, legal matters, finance, or technical specifications, always cross-check the AI's output against authoritative sources.

**Do not share confidential data.** Avoid pasting sensitive personal information, private business data, or confidential client details into public AI tools unless you are using an enterprise plan with privacy guarantees.

**Understand that AI reflects its training data.** AI models can reflect biases present in the data they were trained on. Be critical of outputs that make generalisations about people, communities, or groups.

**Use AI to augment your thinking, not replace it.** The most effective professionals use AI to handle time-consuming drafting, research, and formatting tasks — freeing up their time and mental energy for higher-order thinking, relationship building, and creative problem-solving that AI cannot replicate.

---

## Session 2 — Key Takeaways

- Large Language Models like ChatGPT, Claude, and Gemini generate responses by predicting text based on patterns learned during training. They are powerful but can produce incorrect information.
- The quality of your prompt directly determines the quality of the output. A vague prompt produces a vague result.
- An effective prompt includes a role, a task, context, a format specification, and constraints — not all are required every time, but each adds value.
- Zero-shot prompting works for simple tasks. Few-shot prompting is useful for maintaining style. Chain of thought is powerful for logic and analysis. Role prompting improves expert-level outputs. Iterative refinement shapes drafts into polished results.
- ChatGPT is versatile and widely used. Claude excels at long documents and nuanced writing. Gemini integrates seamlessly with Google Workspace.
- Always verify important information from AI tools, keep sensitive data private, and treat AI as an assistant rather than an authority.

---

## Prompt Quick Reference

Use this template as a starting point for any AI task:

```
You are a [role / expert type].

[Task instruction — what do you want the AI to do?]

Context: [Who is this for? What is the background? What is the goal?]

Format: [How should the output be structured? Email, table, bullet points, code, paragraphs?]

Constraints: [Word limit, tone, things to include or avoid, reading level]
```

---

## Recommended Tools and Resources

| Resource | Link |
|---|---|
| ChatGPT | <https://chat.openai.com> |
| Claude | <https://claude.ai> |
| Gemini | <https://gemini.google.com> |
| Anthropic Prompt Engineering Guide | <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview> |
| OpenAI Prompt Engineering Guide | <https://platform.openai.com/docs/guides/prompt-engineering> |

---

*© Evolve Robotics India | Class Notes v1.0 | Kozhikode & Kochi*
