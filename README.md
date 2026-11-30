# Ex.No.4 – EXP 4: Generate the Prompt and Evaluate the Following Prompt Patterns

### **DATE:** 30/11/2026

### **REGISTER NUMBER:** Sridharan B

## AIM

To write and execute prompts using different prompt engineering patterns and compare their outputs using different AI tools. The prompt patterns include:

1. Zero-shot Prompting
2. Few-shot Prompting
3. Chain of Thought Prompting
4. Persona Pattern
5. Reverse Prompting
6. Graph Prompting
7. Active Prompting

To evaluate the generated responses using an evaluation method called **Rubrics**.

## USE CASE: IoT-BASED SMART MANUFACTURING AND PREDICTIVE MAINTENANCE SYSTEM

### Explanation

The manufacturing industry uses automation to improve production efficiency and reduce manual work. An IoT-based Smart Manufacturing System uses IoT sensors, embedded controllers, and Artificial Intelligence to monitor machines and production processes.

The system collects real-time data such as temperature, vibration, pressure, and energy consumption. It analyzes the collected data to identify machine faults and predict maintenance requirements.

### Main Objectives

1. Improve production efficiency by 30%.
2. Minimize machinery downtime using predictive maintenance.
3. Enable real-time monitoring and remote control.
4. Reduce energy consumption by optimizing manufacturing processes.

## PROCEDURE

### 1. Zero-shot Prompting

**Definition:**

Zero-shot Prompting is a technique in which an AI model is given a task without providing any examples. The model generates an answer based on its existing knowledge and understanding.

**Prompt:**

"Explain how an IoT-based Smart Manufacturing System improves production efficiency, reduces machine downtime, and saves energy in manufacturing industries."

**Generated Output:**

An IoT-based Smart Manufacturing System uses sensors and intelligent controllers to monitor industrial machines in real time. It collects machine data such as temperature, vibration, and pressure.

Artificial Intelligence analyzes the collected data to identify possible machine failures. Predictive maintenance helps industries repair machines before breakdowns occur. This improves production efficiency, reduces downtime, and saves energy.

**Applications:**

1. Industrial automation.
2. Real-time machine monitoring.
3. Predictive maintenance.
4. Energy management.

**Benefits:**

1. No examples are required.
2. Saves time when generating responses.
3. Provides quick and direct answers.
4. Useful for general-purpose questions.

### 2. Few-shot Prompting

**Definition:**

Few-shot Prompting is a technique in which a few examples are provided to the AI model before asking it to perform a task. These examples help the model understand the expected format and response pattern.

**Prompt:**

"Identify the problem and provide an IoT-based solution using the following examples.

Example 1:
Problem: Machine overheating.
Solution: Install temperature sensors to monitor machine temperature.

Example 2:
Problem: High energy consumption.
Solution: Use smart energy meters to monitor and optimize energy usage.

Now solve the following problems:

Problem 1: Unexpected machine failure.

Problem 2: Excessive machine vibration.

Problem 3: Production delay."

**Generated Output:**

| Problem | IoT-Based Solution |
|---|---|
| Unexpected machine failure | Use predictive maintenance sensors to identify faults early |
| Excessive machine vibration | Install vibration sensors to detect abnormal movements |
| Production delay | Use real-time production monitoring systems to identify bottlenecks |

**Applications:**

1. Industrial problem-solving.
2. Machine fault identification.
3. Automated report generation.
4. Classification of manufacturing problems.

**Benefits:**

1. Provides outputs in the expected format.
2. Improves response consistency.
3. Helps solve similar problems.
4. Reduces ambiguity in instructions.

### 3. Chain of Thought Prompting

**Definition:**

Chain of Thought Prompting is a technique that encourages an AI model to solve a problem through a structured sequence of steps and provide a clear explanation of its approach.

**Prompt:**

"Analyze how an IoT-based Smart Manufacturing System can reduce machine downtime. Explain the process step by step, from collecting sensor data to detecting faults and scheduling maintenance. Provide a concise explanation of each step."

**Generated Output:**

**Step 1: Data Collection**

IoT sensors collect machine information such as temperature, vibration, and pressure.

**Step 2: Data Processing**

The collected data is transferred to a central monitoring system for analysis.

**Step 3: Fault Detection**

Machine learning algorithms analyze the data and identify abnormal machine conditions.

**Step 4: Predictive Maintenance**

The system identifies possible machine failures before they happen.

**Step 5: Maintenance Scheduling**

Maintenance teams receive alerts and schedule repairs to prevent unexpected breakdowns.

**Applications:**

1. Predictive maintenance.
2. Industrial fault diagnosis.
3. Production process optimization.
4. Automated decision support.

**Benefits:**

1. Provides structured explanations.
2. Makes complex processes easier to understand.
3. Helps identify individual problem-solving stages.
4. Improves the clarity of technical reports.

### 4. Persona Pattern

**Definition:**

Persona Pattern is a prompt engineering technique in which the AI model is assigned a specific role or identity to generate responses from a particular professional perspective.

**Prompt:**

"Act as an Industrial Automation Engineer. Explain how you would design an IoT-based Smart Manufacturing System using sensors, embedded controllers, cloud computing, and Artificial Intelligence. Include the system architecture, working process, and expected benefits."

**Generated Output:**

As an Industrial Automation Engineer, I would design a smart manufacturing system using the following components:

1. **IoT Sensors:** Collect temperature, vibration, and pressure data from machines.
2. **Embedded Controllers:** Process sensor information and control industrial equipment.
3. **Cloud Computing:** Store and manage collected machine data.
4. **Artificial Intelligence:** Analyze machine performance and predict possible failures.
5. **Monitoring Dashboard:** Display machine conditions and provide alerts to operators.

This system improves production efficiency, reduces maintenance costs, and supports remote machine monitoring.

**Applications:**

1. Industrial engineering.
2. Factory automation.
3. Equipment monitoring.
4. Technical system design.

**Benefits:**

1. Provides professional-level responses.
2. Generates role-specific information.
3. Improves relevance to the selected domain.
4. Helps understand real-world industrial applications.

### 5. Reverse Prompting

**Definition:**

Reverse Prompting is a technique in which the AI model first asks questions to understand the user's requirements. Based on the user's answers, it develops a suitable prompt or solution.

**Prompt:**

"I want to develop an IoT-based Smart Manufacturing System. Before suggesting a solution, ask me five important questions about the manufacturing process, machines, sensors, connectivity, and maintenance requirements. After receiving my answers, prepare a suitable system design and implementation plan."

**Generated Output:**

The AI model generates the following questions:

1. What type of manufacturing industry will use this system?
2. Which machines need real-time monitoring?
3. What types of sensors are required to collect machine data?
4. Which communication technology will be used, such as Wi-Fi, MQTT, or Bluetooth?
5. What type of predictive maintenance and alert system is required?

After receiving the answers, the AI model can generate a customized system design and implementation plan.

**Applications:**

1. Requirement gathering.
2. Project planning.
3. Software development.
4. Industrial system design.

**Benefits:**

1. Helps understand user requirements.
2. Reduces incorrect assumptions.
3. Produces customized solutions.
4. Improves communication between users and AI.

### 6. Graph Prompting

**Definition:**

Graph Prompting is a technique in which information is represented using nodes and relationships or connections. It helps an AI model understand the relationships between different components of a system.

**Prompt:**

"Create a graph representation of an IoT-based Smart Manufacturing System. Include IoT sensors, embedded controllers, cloud storage, AI-based fault detection, predictive maintenance, and the monitoring dashboard. Explain the relationship between each component using nodes and edges."

**Generated Output:**

**Graph Representation:**

```text
        IoT Sensors
             |
             v
    Embedded Controller
             |
             v
       Cloud Storage
             |
             v
     AI-Based Analysis
             |
             v
      Fault Detection
             |
             v
   Predictive Maintenance
             |
             v
    Monitoring Dashboard
             |
             v
      Alert to Operator
```

**Explanation:**

1. IoT sensors collect machine data.
2. Embedded controllers process the sensor data.
3. Cloud storage stores the collected information.
4. AI analyzes the data to detect abnormal conditions.
5. Predictive maintenance identifies possible failures.
6. The monitoring dashboard displays machine status and alerts.

**Applications:**

1. System architecture representation.
2. Industrial workflow visualization.
3. Relationship mapping.
4. Process monitoring.

**Benefits:**

1. Makes complex systems easier to understand.
2. Clearly represents relationships.
3. Improves visualization of workflows.
4. Helps identify connections between components.

### 7. Active Prompting

**Definition:**

Active Prompting is a technique in which the AI model actively identifies missing information or uncertainty and asks for additional details to improve the accuracy and relevance of its response.

**Prompt:**

"Act as an AI manufacturing consultant. Help me develop an IoT-based Smart Manufacturing System. First, identify any missing information about machine types, sensor requirements, production targets, and maintenance procedures. Ask relevant clarification questions before generating the final system design. If any assumptions are necessary, clearly mention them."

**Generated Output:**

The AI model identifies the following information that needs clarification:

1. Machine Information: What types of machines are used in the factory?
2. Sensor Requirements: Which parameters should be monitored?
3. Production Target: What is the expected production capacity?
4. Maintenance: How frequently are machines maintained?
5. Connectivity: What communication network is available?

After receiving the additional information, the AI model can refine the proposed system design and provide a more accurate solution.

**Applications:**

1. Interactive problem-solving.
2. Industrial requirement analysis.
3. Project development.
4. System optimization.

**Benefits:**

1. Improves response accuracy.
2. Identifies missing information.
3. Supports interactive communication.
4. Produces more relevant solutions.

## EVALUATION USING RUBRICS

**Definition:**

A rubric is an evaluation method used to assess the quality of generated AI responses based on predefined criteria such as accuracy, relevance, clarity, completeness, and usefulness.

### Evaluation Criteria

| Criteria | Marks |
|---|---:|
| Accuracy | 5 |
| Relevance | 5 |
| Clarity | 5 |
| Completeness | 5 |
| Usefulness | 5 |
| **Total** | **25** |

### Comparison of Different AI Tools

The same prompts can be entered into different AI tools, such as ChatGPT, Google Gemini, and Claude. Their generated responses can be evaluated using the following rubric.

| AI Tool | Accuracy | Relevance | Clarity | Completeness | Usefulness |
|---|---:|---:|---:|---:|---:|
| ChatGPT | /5 | /5 | /5 | /5 | /5 |
| Google Gemini | /5 | /5 | /5 | /5 | /5 |
| Claude | /5 | /5 | /5 | /5 | /5 |

**Scoring Method:**

- 5 – Excellent
- 4 – Very Good
- 3 – Good
- 2 – Average
- 1 – Poor

**Evaluation Procedure:**

1. Enter the same prompt into all three AI tools.
2. Collect the generated responses.
3. Compare the responses based on the five evaluation criteria.
4. Assign marks from 1 to 5 for each criterion.
5. Calculate the total score out of 25.
6. Identify which AI tool provides the most suitable response.

**Evaluation Result:**

The rubric method helps identify the quality of AI-generated responses based on accuracy, relevance, clarity, completeness, and usefulness. The AI tool with the highest total score can be considered the best-performing tool for the selected task.

## CONCLUSION

The seven prompt engineering patterns were successfully studied and applied to the IoT-based Smart Manufacturing System. Each prompting technique demonstrated a different approach to generating AI responses. The rubric-based evaluation method provides a systematic way to compare the responses generated by different AI tools.

## RESULT

Thus, the seven prompt patterns were successfully implemented, and their generated outputs were evaluated using the rubric-based evaluation method.
