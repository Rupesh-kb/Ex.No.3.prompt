# Ex.No.3-Scenario-Based Report Development Utilizing Diverse Prompting Techniques for the the following Prompt Engineering types with examples - Straightforward Prompts - Tabular Format Prompting - Missing Word Prompting - Preceding Question Prompting.

### DATE:7/12/26                                                                        
### REGISTER NUMBER : 212224060223
### Aim: To write the prompts for these following prompt types and evaluate that using any one method 1. Straightforward Prompts, 2. Tabular Format Prompting 3.Preceding Question Prompting and 4. Missing Word Prompting
### Use-Case:
 "Generative AI for Blogs, Articles, Reports and Documentation"
### Problem Statement
Creating blogs, articles, reports, and technical documentation manually requires considerable time and effort. Writers often face difficulties in organizing information, maintaining proper structure, choosing suitable language, and presenting content clearly.

The aim of this experiment is to use Generative AI with different prompting techniques to generate well-structured written content. Four prompting techniques—Straightforward Prompting, Tabular Format Prompting, Preceding Question Prompting, and Missing Word Prompting—are used to generate content and compare their effectiveness.

### Algorithm:
1.	Straightforward Prompts:
    A straightforward prompt directly tells the AI what content to generate without providing additional examples or complex instructions.
2.	Tabular Format Prompting:
    In this technique, the prompt instructs the AI to present information in a table format. It helps organize information clearly and makes comparison easier.
4. Preceding Question Prompting:
   In this technique, the AI is given a question before the main instruction. The preceding question helps establish the context and guides the AI to generate more relevant content.
5. Missing Word Prompting:
    In this technique, some important words or phrases are intentionally left blank in the prompt. The AI is instructed to complete the missing information and generate content based on it.

### Conclusion 
### 1. Straight-forward Prompting:
  **EXAMPLE 1** 
  
   PROMPT: 
 > Write a blog on the topic "Applications and Importance of Machine Learning". Explain what machine learning is, how it works, its different types, applications, advantages, disadvantages, and future scope. Use simple English and organize the blog with a suitable title, introduction, headings, and conclusion. Keep the content around 100 words.
 
   RESULT:
   
   Applications and Importance of Machine Learning
Machine Learning (ML) is a branch of Artificial Intelligence that allows computers to learn from data and make decisions without being directly programmed. It works by analyzing data, identifying patterns, and making predictions. The three main types are Supervised Learning, Unsupervised Learning, and Reinforcement Learning. Machine Learning is widely used in healthcare, banking, education, online shopping, and self-driving cars. Its advantages include saving time, improving accuracy, and automating tasks. However, it requires large amounts of data and may sometimes produce incorrect results. In the future, Machine Learning will play an important role in robotics, healthcare, automation, and smart technologies.

 **EXAMPLE 2**

Prompt:

> Write a blog on the topic "The Impact of Internet of Things (IoT) in Everyday Life". Explain what IoT is, how it works, its applications, advantages, disadvantages, and future scope. Use simple English and organize the blog with a suitable title, introduction, headings, and conclusion. Keep the content around 150 words.

Response:

The Internet of Things (IoT) is a technology that connects physical devices to the internet. These devices collect and share data to perform tasks automatically. IoT works using sensors, internet connections, and smart devices.

IoT is used in smart homes, healthcare, agriculture, transportation, and industries. Smart watches monitor health, while smart home devices control lights and fans automatically. In agriculture, IoT helps monitor soil moisture and water plants.

The main advantages of IoT are automation, time saving, improved efficiency, and remote monitoring. However, it also has disadvantages such as security risks, privacy issues, and internet dependency.

In the future, IoT will improve smart cities, healthcare, and industrial automation. Overall, IoT makes everyday life easier, smarter, and more connected.

### 2. Tabular Format Prompting:
**EXAMPLE 1**

PROMPT:
```
Create a blog on "Applications and Importance of Machine Learning".

Present the main information in a table with the following columns:

Application of Machine Learning

How it is used

Advantages

Real-world example
```

RESULT:

| Application     | How it is Used                              | Advantages            |
|-----------------|---------------------------------------------|-----------------------|
| Healthcare      | Helps detect diseases from medical data     | Early diagnosis       |
| Banking         | Identifies suspicious transactions           | Fraud detection       |
| Education       | Provides personalized learning              | Better learning       |
| Transportation  | Helps self-driving vehicles                  | Improved safety       |
| E-commerce      | Recommends products to customers             | Better user experience|

**EXAMPLE 2**

Prompt:
```
Create a blog on "The Impact of Internet of Things (IoT) in Everyday Life".

Present five major applications of IoT in a table with these columns:

1. Application
2. How it is used
3. Advantages
```
Response:

IoT connects everyday devices to the internet and allows them to exchange information automatically.

| Application | How it is Used | Advantages |
|---|---|---|
| Smart Homes | Controls lights, fans, and appliances | Saves energy |
| Healthcare | Monitors patient health using smart devices | Remote monitoring |
| Agriculture | Monitors soil moisture and weather | Saves water |
| Transportation | Tracks vehicles and traffic | Better traffic management |
| Industries | Monitors machines and equipment | Improves productivity |

### 3.Preceding Question Prompting

**EXAMPLE 1**

PROMPT-1:

> How does Machine Learning help computers learn from data and make predictions without being explicitly programmed for every task? What are its major applications in our daily lives?

RESULT:
 Machine Learning (ML) is a branch of Artificial Intelligence that allows computers to learn from data and make predictions without being explicitly programmed for every task. It works by collecting data, identifying patterns, and using those patterns to predict results. As more data is provided, the system can improve its performance. The three main types are Supervised Learning, Unsupervised Learning, and Reinforcement Learning. For example, Machine Learning helps computers recognize images and understand user behaviour.

PROMPT-2:

> Based on these question, write a detailed blog titled "Applications and Importance of Machine Learning".

RESULT:
Machine Learning has many applications in our daily lives. In healthcare, it helps detect diseases. In banking, it identifies fraudulent transactions. In education, it provides personalized learning. In transportation, it supports self-driving vehicles and traffic prediction. Online shopping platforms use it to recommend products. It is also used in voice assistants, face recognition, email spam detection, and movie recommendations. Thus, Machine Learning makes our daily activities easier, faster, and smarter.

**EXAMPLE 2**

Prompt:

> How does the Internet of Things connect everyday devices to the internet, and how does it help people in their daily activities?

> Based on this question, write a blog titled "The Impact of Internet of Things (IoT) in Everyday Life". Include its working principle, major applications, advantages, disadvantages, and future scope. Use simple English and keep the content around 150 words.

Response:

The Impact of Internet of Things (IoT) in Everyday Life

The Internet of Things (IoT) connects physical devices to the internet, allowing them to collect and exchange data. It works through sensors, software, and internet connectivity. These devices can communicate and perform tasks with minimum human effort.

IoT is used in smart homes to control appliances, in healthcare to monitor patients, and in agriculture to check soil conditions. It is also used in transportation for vehicle tracking and traffic management.

IoT saves time, reduces human effort, improves efficiency, and supports remote monitoring. However, security risks, privacy problems, and internet dependency are some of its disadvantages.

In the future, IoT will play an important role in smart cities, automation, and advanced healthcare. It will make everyday activities more convenient and efficient.

### 4.Missing Word Prompting:
**EXAMPLE 1**

PROMPT:
```
Complete the following sentences by filling in the missing words and use the completed information to generate a blog.
ML stands for __________.
Machine Learning allows computers to learn from __________.
The three major types of Machine Learning are __________, __________, and __________.
Machine Learning is used in healthcare for __________.
One major challenge of Machine Learning is __________.
```
RESULT:

ML stands for Machine Learning.



Computers learn from data.



Supervised, Unsupervised, and Reinforcement Learning.



Disease detection and prediction.



Data privacy, bias, and data quality issues.

**EXAMPLE 2**

Prompt:
```
Complete the following sentences by filling in the missing words:

1. IoT stands for __________.
2. IoT connects physical devices through the __________.
3. IoT devices collect information using __________.
4. Smart watches are an example of IoT in __________.
5. One major disadvantage of IoT is __________.
```

Response:

IoT stands for Internet of Things. It connects physical devices through the internet and allows them to exchange information. These devices collect information using sensors. Smart watches are an example of IoT in healthcare.

IoT is widely used in smart homes, agriculture, transportation, and industries. It helps control home appliances, monitor crops, track vehicles, and improve industrial performance.

The main advantages of IoT are automation, time saving, remote monitoring, and improved efficiency. However, security and privacy risks are major disadvantages. Internet connectivity is also required for many IoT applications.

In the future, IoT will support smart cities, advanced healthcare, and industrial automation. It will make everyday activities easier and more convenient.

### Evaluation Using Quality-Based Evaluation Method:
The four prompting techniques can be evaluated using a quality-based scoring method.

Evaluation Criteria:
1. Relevance – How closely the output matches the topic.
2. Clarity – How easy the generated content is to understand.
3. Completeness – Whether all required information is included.
4. Organization – How well the content is structured.

| Prompting Type       | Relevance (5) | Clarity (5) | Completeness (5) | Organization (5) | Total (20) |
|----------------------|---------------|-------------|------------------|------------------|-----------|
| Straightforward      | 5             | 5           | 4                | 5                | 19        |
| Tabular Format       | 5             | 5           | 4                | 5                | 19        |
| Preceding Question   | 5             | 5           | 5                | 5                | 20        |
| Missing Word         | 4             | 4           | 4                | 4                | 16        |

### Summary:
| Prompting Type       | Main Approach                                      | Output Characteristics                         | Best Use |
|----------------------|----------------------------------------------------|------------------------------------------------|----------|
| Straightforward      | Gives direct instructions to AI                   | Simple and quick content generation            | Basic blogs and articles |
| Tabular Format       | Requests information in table format              | Well-organized and easy-to-compare information  | Reports and comparisons |
| Preceding Question   | Provides a question before the main instruction   | Detailed and context-based content              | Detailed blogs and articles |
| Missing Word         | Leaves blanks for AI to complete                   | Focuses on filling missing information          | Knowledge-based content |
# Conclusion: 
Preceding Question Prompting achieved the highest score because it generated relevant, clear, complete, and well-organized content. Straightforward and Tabular Format Prompting also produced good results, while Missing Word Prompting provided comparatively limited details.
# Result:
Thus the Prompts were exected succcessfully.

