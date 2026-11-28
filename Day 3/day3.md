**Agentic AI – LangChain, Prompt Evaluation and AI Agents**



📌 **Overview**



This project explores the fundamentals of AI agent development using LangChain, Groq API and the GPT-OSS-20B model.



The project focuses on building a business-specific AI chatbot, creating automated test cases, evaluating prompt performance, experimenting with temperature settings and understanding the differences between traditional programming, LLM calls and AI agents.



The chatbot is designed for Elegant Styles Clothing Store, a fictional clothing business.



**🎯 Objectives**



Understand the LangChain agent framework.



Create dynamic business-specific system prompts.



Build automated test cases using CSV files.



Evaluate chatbot responses using keyword matching.



Calculate chatbot accuracy using test pass rates.



Improve system prompts through iterative testing.



Understand the impact of temperature on LLM responses.



Differentiate between plain code, LLM calls and AI agents.



🛠️ **Technologies Used**



Python



Google Colab



LangChain



LangChain Groq



Groq API



GPT-OSS-20B



Pandas



Matplotlib



JSON



CSV



🧪 **Tasks and Experiments**



Task 1: Business-Specific AI Assistant



Developed a customer support assistant for Elegant Styles Clothing Store using LangChain's create\_agent() function.



Product Catalogue



Product



Price



Cotton Kurti



₹399



Saree



₹999



Dress



₹799



Leggings



₹249



Dupatta



₹199



Business Policies



Free delivery on orders above ₹999.



Returns accepted within 7 days of delivery.



Cash on delivery and UPI payment options.



English and Telugu language support.



The system prompt consists of four major components:



ROLE: Defines the assistant's responsibility.



FACTS: Provides business information and policies.



RULES: Controls chatbot behaviour and prevents unsupported claims.



FORMAT: Defines response length, language and tone.



Learning Outcome: Understand how dynamic system prompts can customize AI assistants for different businesses.



Task 2: Automated Test Case Evaluation



Created a tests.csv file containing ten customer questions and their expected keywords.



Customer Question



Expected Keyword



What is the price of a cotton kurti?



399



How much does a saree cost?



999



What is the price of a dress?



799



How much are leggings?



249



What is the price of a dupatta?



199



When can I get free delivery?



999



What is your return policy?



7 days



Can I pay using UPI?



UPI



Do you accept cash on delivery?



cash on delivery



Do you offer a 50 percent discount?



I'll check with the owner



Each chatbot response is evaluated using case-insensitive keyword matching.



PASS: The response contains the expected keyword.



FAIL: The response does not contain the expected keyword.



Pass Rate Formula



Pass Rate = (Number of Passed Tests / Total Tests) × 100



Learning Outcome: Understand how automated evaluation helps measure chatbot performance.



Task 3: Prompt Improvement



Improved the original system prompt by adding an accuracy instruction.



ACCURACY RULE:

When answering customer questions, explicitly include

the relevant price, policy duration or payment method

exactly as provided in FACTS.



Executed the same ten test cases using both the original and improved system prompts.



The pass rates are compared to determine whether the prompt modification improves, reduces or maintains performance.



Learning Outcome: Understand iterative prompt engineering and performance optimization through systematic testing.



Task 4: Temperature Experiment



Experimented with different temperature settings to understand response variability.



Temperature



Purpose



0.2



Generate relatively focused and consistent responses



1.0



Explore greater response variability



The same test cases are executed twice using temperature 1.0.



The experiments compare:



Generated responses



Passed and failed test cases



Overall pass rates



Changes in response wording



Changes in test status



Learning Outcome: Understand how temperature influences LLM response consistency and variability.



Task 5: Plain Code vs LLM vs AI Agent



Identified three business operations and classified them based on their implementation requirements.



Business Operation



Implementation



Reason



Calculate total order price



Plain Code



Uses fixed mathematical calculations



Classify customer messages



One LLM Call



Requires natural language understanding



Process customer orders



AI Agent



May require multiple tools, decisions and actions



Proposed AI Agent Workflow



Customer Request

&#x20;      ↓

Understand Customer Intent

&#x20;      ↓

Check Product Availability

&#x20;      ↓

Calculate Total Price

&#x20;      ↓

Collect Customer Details

&#x20;      ↓

Verify Order Details

&#x20;      ↓

Customer Approval

&#x20;      ↓

Confirm Order



Learning Outcome: Understand when to use traditional programming, a single LLM call or a tool-enabled AI agent.



✨ Key Features



Business-specific AI assistant



LangChain agent integration



Dynamic system prompts



CSV-based automated testing



Keyword-based response evaluation



Pass rate calculation



Prompt performance comparison



Temperature experimentation



Response consistency analysis



Data visualization using Matplotlib



Automated CSV evaluation reports



📊 Experiment Results



Experiment



Temperature



Pass Rate



Original Prompt



0.2



To be recorded



Improved Prompt



0.2



To be recorded



High Temperature – Run 1



1.0



To be recorded



High Temperature – Run 2



1.0



To be recorded



The actual pass rates are generated during notebook execution and exported to evaluation\_summary.csv.



📂 **Project Structure**



Agentic-AI-LangChain-Evaluation/

│

├── Agentic\_AI.ipynb

├── tests.csv

├── baseline\_results.csv

├── improved\_results.csv

├── temperature\_run1.csv

├── temperature\_run2.csv

├── evaluation\_summary.csv

└── README.md



The evaluation CSV files are generated when the corresponding notebook cells are executed.



⚙️ **Installation and Setup**



Step 1: Install Required Libraries



pip install langchain langchain-groq pandas matplotlib



Step 2: Generate a Groq API Key



Visit:



https://console.groq.com/keys



Step 3: Configure Google Colab Secrets



Add your Groq API key to Google Colab Secrets with the name:



GROQ\_API\_KEY



Enable notebook access for the secret.



Step 4: Initialize the LLM



from langchain\_groq import ChatGroq

from google.colab import userdata



llm = ChatGroq(

&#x20;   model="openai/gpt-oss-20b",

&#x20;   temperature=0.2,

&#x20;   api\_key=userdata.get("GROQ\_API\_KEY")

)



Step 5: Create the LangChain Agent



from langchain.agents import create\_agent



agent = create\_agent(

&#x20;   model=llm,

&#x20;   tools=\[],

&#x20;   system\_prompt=SYSTEM

)



Step 6: Run the Notebook



Define the business details and system prompt.



Create or upload the tests.csv file.



Execute the baseline tests.



Improve the system prompt and repeat the tests.



Perform temperature experiments.



Generate evaluation reports and visualizations.



📚 **Key Concepts Learned**



Concept



Description



LangChain



Framework for developing LLM-powered applications



AI Agent



System that can use a model and tools to accomplish tasks



System Prompt



Instructions that define AI behaviour



Dynamic Prompting



Incorporating variable information into prompts



Automated Testing



Evaluating responses using predefined test cases



Keyword Matching



Checking whether expected text appears in responses



Pass Rate



Percentage of successfully passed test cases



Prompt Engineering



Designing and improving instructions for LLMs



Temperature



Parameter that influences response randomness



Pandas



Library for data processing and analysis



Matplotlib



Library for visualizing experiment results



CSV



File format for storing test cases and evaluation results



🔐 Security



API keys are managed using Google Colab Secrets.



Sensitive credentials should never be hardcoded.



API keys should not be committed to GitHub.



Business-specific rules help reduce unsupported responses.



⚠️ Current Limitations



Keyword matching does not guarantee complete factual correctness.



LLM responses may vary between executions.



The chatbot currently uses tools=\[].



Automatic inventory checking and order processing are not implemented.



Evaluation is limited to ten customer questions.



🚀 **Future Enhancements**



Implement automatic tool and function calling.



Integrate inventory management systems.



Add persistent conversation memory.



Implement semantic and LLM-based evaluation.



Integrate databases for customer and order management.



Expand automated test coverage.



Implement Retrieval-Augmented Generation (RAG).



Develop multi-agent workflows.



Build a web-based customer support chatbot.



Automate business operations using AI agents.



📝 **Conclusion**



This project provides hands-on experience with LangChain, AI agent development, automated LLM evaluation, prompt optimization and temperature experimentation.



It demonstrates how systematic testing can help improve AI assistant reliability and establishes a strong foundation for developing tool-enabled AI agents and real-world business automation solutions.

