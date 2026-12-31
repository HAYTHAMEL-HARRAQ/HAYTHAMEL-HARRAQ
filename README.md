<img src="assets/header.svg" width="100%" alt="Haitam El-Harraq. One line drawn under the name turns into a heartbeat, a pass, a price chart and a bounding box.">

**Big Data & AI engineering student at ENSA Tétouan (Morocco)**, with a maths foundation from Classes Préparatoires MP.
I like building end-to-end systems rather than isolated models: computer vision, streaming data pipelines, LLM/RAG applications and the backends that ship them.

**Looking for a 6-month end-of-studies internship (PFE) in AI/ML, Data Engineering or Software Engineering, in Europe, starting February–March 2027.**

[Portfolio](https://haythamel-harraq.github.io/) · [LinkedIn](https://www.linkedin.com/in/haitam-el-harraq) · [ecgenai.com](https://ecgenai.com)

## Projects

### [TACTIQ AI](https://github.com/HAYTHAMEL-HARRAQ/tactiq-ai)

<a href="https://github.com/HAYTHAMEL-HARRAQ/tactiq-ai"><img src="assets/tactiq-ai.svg" width="100%" alt="Players and ball boxed in a camera view of a football pitch, with the same players moving in sync on a flat 2D pitch."></a>

Football video in, tactical analysis out. It finds the players, referees and ball, tracks them, splits the teams by shirt colour and maps everyone onto a 105 x 68 m pitch. From there it measures possession, passing networks, team shape and pressing, and writes a report where each finding is tied to its measurement.

<sub>YOLO11 · ByteTrack · homography · FastAPI · React · PostgreSQL · Docker</sub> · [Code](https://github.com/HAYTHAMEL-HARRAQ/tactiq-ai)

### [ECGenAI](https://ecgenai.com)

<a href="https://ecgenai.com"><img src="assets/ecgenai.svg" width="100%" alt="A paper ECG is scanned: each lead is boxed on the sheet and redrawn as a clean digital signal on a screen."></a>

My own product, as founder and lead developer. It turns paper and scanned ECGs into structured 500 Hz signals: RT-DETR finds each lead on the page and a BiLSTM rebuilds the trace. The export formats came out of interviews with practising physicians. Validation correlation: **0.956**.

<sub>TensorFlow · RT-DETR (ConvNeXt-Tiny) · BiLSTM · REST API · AWS S3</sub> · [ecgenai.com](https://ecgenai.com), code is private

### [BALDCRO](https://haythamel-harraq.github.io/#projects)

<a href="https://haythamel-harraq.github.io/#projects"><img src="assets/baldcro.svg" width="100%" alt="Shots fly at goal on a printed shot map while a step chart adds up expected goals for the two teams."></a>

Football scouting and tactics on free, open data. The first version streamed a paid API through Kafka and Spark and stopped when the subscription ended, so I rebuilt it on open data with my own xG and expected-threat models, similar-player search and live match replays. The xG model reaches **0.802 ROC AUC** on four tournaments it never saw.

<sub>Kafka · Spark Structured Streaming · DuckDB · LightGBM · FastAPI · D3</sub> · code is private, [details on my site](https://haythamel-harraq.github.io/#projects)

### [Web3 ad fraud detection](https://github.com/HAYTHAMEL-HARRAQ/web3-adfraud-escrow)

<a href="https://github.com/HAYTHAMEL-HARRAQ/web3-adfraud-escrow"><img src="assets/web3-adfraud-escrow.svg" width="100%" alt="A graph of wallets reveals a ring funded by one source; its claims are blocked by the escrow while honest claims are paid."></a>

Smart contracts that check for fraud before they pay. A Python engine rebuilds the graph of wallets and funders, scores each reward claim and signs the score; the escrow then pays, holds or blocks it. In the local demo, on simulated wallets, all 343 honest claims were paid and 164 of 172 fraudulent ones were stopped.

<sub>Solidity · Hardhat · graph features · gradient boosting · EIP-712 · FastAPI</sub> · [Code](https://github.com/HAYTHAMEL-HARRAQ/web3-adfraud-escrow)

### [Invoice document AI](https://haythamel-harraq.github.io/#projects)

<a href="https://haythamel-harraq.github.io/#projects"><img src="assets/document-ai-platform.svg" width="100%" alt="A crooked scanned invoice straightens, its fields are read into a form with a confidence bar each, and the total is checked."></a>

Reads scanned or photographed invoices, picks out each field with a confidence score, checks that the totals add up and sends the doubtful ones to a person. On synthetic invoices in layouts it had never seen, **99%** of fields were right and 76% of invoices needed no review.

<sub>RapidOCR · LightGBM · FastAPI · SQLite · Prometheus · Docker</sub> · code is private, [details on my site](https://haythamel-harraq.github.io/#projects)

### [Financial intelligence engine](https://github.com/HAYTHAMEL-HARRAQ/financial-intelligence-engine)

<a href="https://github.com/HAYTHAMEL-HARRAQ/financial-intelligence-engine"><img src="assets/financial-intelligence-engine.svg" width="100%" alt="A price line leaves its normal band on a day of heavy volume; the move is flagged and linked to a headline."></a>

Collects market data and headlines, flags unusual days in price, volume and news, and explains each one: was it the market or the company, and is there a story behind it? Runs locally with free sources. The stock in the animation comes from the offline demo and is fictional.

<sub>FinBERT / VADER · Isolation Forest · robust z-scores · Streamlit · SQLite</sub> · [Code](https://github.com/HAYTHAMEL-HARRAQ/financial-intelligence-engine)

## More projects

### [Schema-drift ingestion engine](https://haythamel-harraq.github.io/#projects)

<a href="https://haythamel-harraq.github.io/#projects"><img src="assets/schema-drift-engine.svg" width="100%" alt="A feed renames its columns overnight; cables unplug, find their field again, and one waits for a person to approve it."></a>

Keeps loading data when a source renames, retypes or reshapes its columns. Confident matches go through, doubtful ones wait for a person, and it writes the SQL and dbt migration for review.

<sub>Python · FastAPI · DuckDB · PostgreSQL · dbt</sub> · code is private, [details on my site](https://haythamel-harraq.github.io/#projects)

### [Self-retraining demand forecaster](https://haythamel-harraq.github.io/#projects)

<a href="https://haythamel-harraq.github.io/#projects"><img src="assets/bike-demand-mlops.svg" width="100%" alt="A cyclist rides over the hourly demand curve; the forecast falls short when summer comes, the model retrains and the forecast fits again."></a>

Forecasts hourly bike-share demand, watches for drift every week and promotes a new model only if it beats the one in production. Average error fell from 51.7 to **35.2 bikes per hour** over eight months of 2011 data.

<sub>scikit-learn · MLflow · FastAPI · Prometheus</sub> · code is private, [details on my site](https://haythamel-harraq.github.io/#projects)

### [Face detection with YOLOv8n](https://github.com/HAYTHAMEL-HARRAQ/yolov8-face-detection)

<a href="https://github.com/HAYTHAMEL-HARRAQ/yolov8-face-detection"><img src="assets/yolov8-face-detection.svg" width="100%" alt="Six drawn faces are boxed one after another, then pixelated for privacy."></a>

A small face detector that also runs in the browser, with a privacy mode that blurs or pixelates every face it finds. About 20 ms per image on a 4-core CPU, without PyTorch.

<sub>YOLOv8n · ONNX Runtime · NumPy · FastAPI · WebGPU</sub> · [Code](https://github.com/HAYTHAMEL-HARRAQ/yolov8-face-detection)

### [Smart university exam system](https://github.com/HAYTHAMEL-HARRAQ/smart-university-exam-system)

<a href="https://github.com/HAYTHAMEL-HARRAQ/smart-university-exam-system"><img src="assets/smart-university-exam-system.svg" width="100%" alt="A wall of exam webcams: one student lifts a phone and is flagged, another looks away, and both alerts reach the proctor."></a>

Team project: online exams with cheating detection from the webcam and a live dashboard for proctors.

<sub>React 19 · TypeScript · Node.js · tRPC · MySQL · TensorFlow.js · YOLOv8</sub> · [Code](https://github.com/HAYTHAMEL-HARRAQ/smart-university-exam-system)

### [Smart-Life](https://github.com/HAYTHAMEL-HARRAQ/Smart-Life)

<a href="https://github.com/HAYTHAMEL-HARRAQ/Smart-Life"><img src="assets/smart-life.svg" width="100%" alt="A sentence about a dream is written word by word while the floating island it describes builds itself."></a>

Write down a dream and get a 3D scene. A planner reads the mood, scale and objects, with an optional local LLM and optional Wan 2.2 text-to-video.

<sub>Python · Hugging Face · Vite · Tailwind</sub> · [Code](https://github.com/HAYTHAMEL-HARRAQ/Smart-Life)

### [Internship-hunting agent](https://haythamel-harraq.github.io/#projects)

<a href="https://haythamel-harraq.github.io/#projects"><img src="assets/job-hunt-agent.svg" width="100%" alt="Job offers slide past a scorer; weak ones drop away, good ones become draft letters that wait to be sent by hand."></a>

Finds offers through official job APIs, scores each one against a CV and drafts a tailored email in French or English. It never sends anything itself.

<sub>Python · tool-calling LLMs · Ollama · SQLite</sub> · code is private, [details on my site](https://haythamel-harraq.github.io/#projects)

### [TinyLlama chatbot](https://github.com/HAYTHAMEL-HARRAQ/tinyllama-chatbot)

<a href="https://github.com/HAYTHAMEL-HARRAQ/tinyllama-chatbot"><img src="assets/tinyllama-chatbot.svg" width="100%" alt="A small llama living in a laptop chews and answers a chat message one word at a time, with no internet connection."></a>

A private chatbot that runs TinyLlama-1.1B-Chat on your own machine.

<sub>Python · Gradio · Hugging Face</sub> · [Code](https://github.com/HAYTHAMEL-HARRAQ/tinyllama-chatbot)

### [HTM: LLM fine-tuning pipeline](https://github.com/HAYTHAMEL-HARRAQ/HTM_CHAT)

<a href="https://github.com/HAYTHAMEL-HARRAQ/HTM_CHAT"><img src="assets/htm-chat.svg" width="100%" alt="A large frozen weight matrix is adjusted by multiplying two thin matrices, the idea behind LoRA fine-tuning."></a>

Prepares a domain dataset, fine-tunes a language model with LoRA and 8-bit quantisation, evaluates it and serves it through an API.

<sub>PyTorch · PEFT / LoRA · Flask</sub> · [Code](https://github.com/HAYTHAMEL-HARRAQ/HTM_CHAT)

### [Cyberattacks by sector](https://github.com/HAYTHAMEL-HARRAQ/cyberattack-analysis)

<a href="https://github.com/HAYTHAMEL-HARRAQ/cyberattack-analysis"><img src="assets/cyberattack-analysis.svg" width="100%" alt="Security incidents rain down and pile up by sector; industry and energy has the tallest pile."></a>

An interactive dashboard (in French) comparing incidents and breach costs across seven sectors, from the Verizon DBIR and IBM reports.

<sub>React · TypeScript · Vite</sub> · [Code](https://github.com/HAYTHAMEL-HARRAQ/cyberattack-analysis)

### [Nexus ML pipeline](https://github.com/HAYTHAMEL-HARRAQ/nexus_ml_pipeline)

<a href="https://github.com/HAYTHAMEL-HARRAQ/nexus_ml_pipeline"><img src="assets/nexus-ml-pipeline.svg" width="100%" alt="Messages stream through pipes: a queue, a batch step, a stack of model versions and an API answering requests."></a>

The pieces of a streaming ML pipeline: a Kafka producer, Spark processing, a model factory with MLflow tracking and an API to serve predictions.

<sub>Kafka · Spark · MLflow · FastAPI</sub> · [Code](https://github.com/HAYTHAMEL-HARRAQ/nexus_ml_pipeline)

## Experience

**Software & AI Engineering Intern · One Mobility – Voltaira** (Tangier Automotive City, 2026, 6 weeks)
Built a document-management platform for an automotive wire-harness plant (Java 21, Spring Boot 3, Angular 19, SQL Server), with PDF extraction (Apache PDFBox), fuzzy search and an LLM/RAG assistant (OpenAI, Ollama / Llama 3, Hugging Face) designed to run on-premise so documents never leave the plant network.
*(Company code, not public.)*

## Tech I use

- **AI / ML:** Python, PyTorch, TensorFlow, scikit-learn, RT-DETR, YOLOv8/v11, XGBoost, LightGBM, computer vision, signal processing
- **GenAI / NLP:** LLMs, RAG, Hugging Face, OpenAI API, Ollama / Llama 3
- **Data engineering:** Apache Kafka, Apache Spark / PySpark Structured Streaming, DuckDB, MongoDB, Hadoop, MLflow, Docker
- **Backend / frontend:** Java 21, Spring Boot 3, Node.js, Express, tRPC, FastAPI, Flask, Angular, React, TypeScript
- **Data & cloud:** SQL, MySQL, SQL Server, AWS S3, Google BigQuery, OCI Vision, Linux, Git

## Languages

Arabic (native) · French (C1) · English (C1) · Spanish (B1)

## Contact

[LinkedIn](https://www.linkedin.com/in/haitam-el-harraq) · [Portfolio](https://haythamel-harraq.github.io/) · [ecgenai.com](https://ecgenai.com)
