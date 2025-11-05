```mermaid
mindmap
  root((AI Learning Map))
    Prerequisites
      Math for AI
        Linear Algebra
        Calculus Fundamental
        Probability & Statistics
      Programming
        Python
        Git & Env
      Data Basics
        Pandas / Numpy
        Data Cleaning
    Intro to AI
      What is AI/ML/DL?
      AI vs ML vs Data Science
      Basic Terminology
    Machine Learning
      Supervised
        Regression
        Classification
      Unsupervised
        Clustering
        Dimensionality Reduction
      Model Evaluation
        Train/Val/Test
        Metrics
      Feature Engineering
    Deep Learning
      Neural Networks
      Training Tricks
      Computer Vision CNN
      Sequence / NLP RNN/Transformer
    Applied AI
      NLP
        Text Preprocess
        Embeddings
        LLMs overview
      Computer Vision
        Image Classification
        Object Detection
      Recommender Systems
    MLOps & Deployment
      Model Serving
      Monitoring
      Experiment Tracking
    Research Skills
      Read Papers
      Benchmarking
      Reproducibility
```

```mermaid
flowchart LR
    A[Start: Programming Basics] --> B[Mathematics for AI]
    B --> C[Data Literacy & Handling]
    C --> D[Introduction to AI & Machine Learning Concepts]
    D --> E[Machine Learning Fundamentals]
    E --> F[Deep Learning Fundamentals]
    F --> G[Data Projects & Mini Experiments]
    G --> H[Ethics & Responsible AI]
    H --> I[Next Step: Choose Your Specialization]
```

```mermaid
flowchart TD
    A[AI Foundation Path] --> B1[Machine Learning Engineer]
    A --> B2[Data Scientist]
    A --> B3[NLP Engineer]
    A --> B4[Computer Vision Engineer]
    A --> B5[MLOps Engineer]
    A --> B6[Deep Learning Researcher]
```

**🚀 1. Machine Learning Engineer Path**
```mermaid
flowchart LR
    A[AI Foundation Path] --> B[Advanced ML Concepts<br/>Regularization, Ensemble, Feature Selection]
    B --> C[Model Optimization<br/>Hyperparameter Tuning, Cross Validation]
    C --> D[ML Frameworks<br/>Scikit-Learn, XGBoost, LightGBM]
    D --> E[Applied ML Projects<br/>End-to-End Pipeline, AutoML]
    E --> F[MLOps Basics<br/>CI/CD, Docker, Deployment]
    F --> G[Scalability & Cloud ML<br/>AWS SageMaker, GCP Vertex AI]
```
**🧠 Machine Learning Engineer**
- ทำอะไรได้บ้าง: สร้างและปรับปรุงโมเดล ML สำหรับ production
- แก้ปัญหา: ทำให้ระบบเรียนรู้จากข้อมูลและทำนายได้อย่างมีประสิทธิภาพ
- ควรรู้: Python, scikit-learn, Feature Engineering, Deployment

**🔍 คำอธิบาย:**
- สายนี้เน้นการ “สร้างและปรับปรุงโมเดลที่นำไปใช้งานจริง”
- ต้องเข้าใจการเลือกโมเดล, ปรับ parameter, ทำ data pipeline, และ deploy ได้จริง
- ทักษะสำคัญ: Feature Engineering, Cross-validation, Model Optimization, CI/CD

**📊 2. Data Scientist Path**
```mermaid
flowchart LR
    A[AI Foundation Path] --> B[Statistics & Hypothesis Testing<br/>p-value, Correlation, A/B Testing]
    B --> C[Data Visualization<br/>Matplotlib, Seaborn, Power BI, Tableau]
    C --> D["Exploratory Data Analysis (EDA)"]
    D --> E[Predictive Modeling<br/>Regression, Classification, Clustering]
    E --> F[Business Intelligence & Communication<br/>Storytelling, Dashboards, Reporting]
    F --> G[Advanced Topics<br/>Causal Inference, Time Series Forecasting]
```
**📊 Data Scientist**
- ทำอะไรได้บ้าง: วิเคราะห์ข้อมูล, หา pattern, สร้าง insight เชิงธุรกิจ
- แก้ปัญหา: ตอบคำถาม “ทำไม” และ “จะเกิดอะไรถ้า...” ด้วยข้อมูล
- ควรรู้: Pandas, Statistics, Visualization, Storytelling

**🔍 คำอธิบาย:**
- สายนี้เน้น “เข้าใจข้อมูลเชิงลึก + สร้าง insight ทางธุรกิจ”
- ต้องอธิบายผลลัพธ์เชิงสถิติให้ทีมเข้าใจได้ง่าย
- ทักษะสำคัญ: EDA, Visualization, Statistics, Data Storytelling

**💬 3. NLP Engineer Path**
```mermaid
flowchart LR
    A[AI Foundation Path] --> B[Text Preprocessing<br/>Tokenization, Lemmatization, Stopwords]
    B --> C[Word Embeddings<br/>Word2Vec, GloVe, FastText]
    C --> D[Transformer Models<br/>BERT, GPT, T5]
    D --> E[Fine-tuning LLMs<br/>HuggingFace, LoRA, Prompt Engineering]
    E --> F[Applied NLP Projects<br/>Chatbot, Translation, Sentiment Analysis]
    F --> G[Responsible NLP<br/>Bias Detection, Explainability]
```
**💬 NLP Engineer**
- ทำอะไรได้บ้าง: พัฒนาโมเดลเข้าใจภาษา เช่น Chatbot, Translation, LLMs
- แก้ปัญหา: ช่วยให้เครื่องเข้าใจและตอบข้อความได้เหมือนมนุษย์
- ควรรู้: Tokenization, Transformer, HuggingFace, Prompt Engineering

**🔍 คำอธิบาย:**
- เน้นการทำให้ “คอมพิวเตอร์เข้าใจภาษา”
- เริ่มจาก Text Preprocess → Embedding → Transformer → Fine-tuning
- ทักษะสำคัญ: NLP Pipeline, HuggingFace, Prompt Engineering, Responsible AI

**🖼️ 4. Computer Vision Engineer Path**
```mermaid
flowchart LR
    A[AI Foundation Path] --> B[Image Preprocessing<br/>Resizing, Normalization, Augmentation]
    B --> C["Convolutional Neural Networks (CNN)"]
    C --> D[Transfer Learning<br/>VGG, ResNet, EfficientNet]
    D --> E[Object Detection & Segmentation<br/>YOLO, Mask R-CNN, OpenCV]
    E --> F[Advanced Topics<br/>GANs, Diffusion Models, Vision Transformers]
    F --> G[Applied Projects<br/>Face Recognition, Medical Imaging, Scene Understanding]
```
**🖼️ Computer Vision Engineer**
- ทำอะไรได้บ้าง: พัฒนาโมเดลมองเห็น เช่น ตรวจจับวัตถุ ใบหน้า หรือภาพทางการแพทย์
- แก้ปัญหา: ทำให้ระบบเข้าใจโลกภาพและวิดีโอ
- ควรรู้: CNN, OpenCV, YOLO, Image Augmentation

**🔍 คำอธิบาย:**
- เน้นการ “สอนให้ AI มองเห็นและเข้าใจภาพ”
- เริ่มจากพื้นฐาน CNN → การตรวจจับวัตถุ → สู่ Generative Models
- ทักษะสำคัญ: PyTorch/TensorFlow, OpenCV, Dataset Labeling, Transfer Learning

**⚙️ 5. MLOps Engineer Path**
```mermaid
flowchart LR
    A[AI Foundation Path] --> B[Software Engineering for ML<br/>Git, Testing, Containerization]
    B --> C[Model Deployment<br/>FastAPI, Flask, Docker]
    C --> D[CI/CD for ML<br/>GitHub Actions, Jenkins]
    D --> E[Monitoring & Logging<br/>Prometheus, Grafana, MLflow]
    E --> F[Scaling ML Systems<br/>Kubernetes, Airflow, Data Pipeline]
    F --> G[Cloud MLOps<br/>AWS, GCP, Azure Machine Learning]
```
**⚙️ MLOps Engineer**
- ทำอะไรได้บ้าง: ดูแล pipeline ตั้งแต่ training → deploy → monitor
- แก้ปัญหา: ทำให้ AI ใช้งานจริงในองค์กรได้อย่างเสถียร
- ควรรู้: Docker, Kubernetes, MLflow, CI/CD, Cloud

**🧩 6. Deep Learning Researcher Path**
```mermaid
flowchart LR
    A[AI Foundation Path] --> B[Mathematical Foundations<br/>Matrix Calculus, Optimization, Probability]
    B --> C[Advanced Deep Learning<br/>RNN, Attention, Transformer]
    C --> D[Generative Models<br/>GANs, Diffusion, VAE]
    D --> E[Research Implementation<br/>Reproducing Papers, Benchmarking]
    E --> F[Scientific Communication<br/>Paper Writing, Experiment Logging, Open Source]
```
**🧬 Deep Learning Researcher**
- ทำอะไรได้บ้าง: วิจัยและพัฒนาโมเดลใหม่ (เช่น Transformer, Diffusion)
- แก้ปัญหา: สร้างวิธีใหม่ให้ AI ฉลาดขึ้นหรือประหยัดทรัพยากร
- ควรรู้: PyTorch, TensorFlow, Paper reading, Math เชิงลึก

**🔍 คำอธิบาย:**
- เน้น “สร้างหรือปรับปรุงเทคนิคใหม่ใน AI”
- ต้องอ่าน paper, ทำ replication, และเขียนรายงานได้
- ทักษะสำคัญ: PyTorch, Math, Paper reading, Experimental Design

| สายอาชีพ                       | โฟกัสหลัก                  | ทักษะสำคัญ                   | เป้าหมายสุดท้าย             |
| ----------------------------- | ------------------------ | ------------------------- | ------------------------ |
| **Machine Learning Engineer** | พัฒนาและ deploy โมเดล     | ML frameworks, MLOps      | ระบบที่ใช้งานจริง            |
| **Data Scientist**            | วิเคราะห์และสื่อสารข้อมูล      | Stats, Visualization      | Data Insight             |
| **NLP Engineer**              | เข้าใจภาษาธรรมชาติ         | Transformer, Tokenization | Chatbot / LLM            |
| **Computer Vision Engineer**  | ประมวลผลภาพและวิดีโอ       | CNN, Detection            | Vision System            |
| **MLOps Engineer**            | เชื่อม ML เข้ากับ Production | Docker, CI/CD, Cloud      | Model Automation         |
| **Deep Learning Researcher**  | วิจัยและพัฒนาเทคนิคใหม่       | Math, DL, Papers          | Publication / Innovation |
