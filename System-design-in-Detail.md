![](media/image1.avif)

## 0 Acknowledgment

We would like to express sincere gratitude to Dr Mahsa Mohaghegh for her excellent teaching on IoT and artificial intelligence-related knowledge, and her professional technical guidance throughout the project development process, as well as providing constructive feedback to help us refine the project prototype and repot. We would also like to thank Saba Mustafa for carefully reviewing our assignments, overseeing laboratory work. Lastly, we would like to extend our gratitude to Teacher Wu Zengde, our Chinese counterpart, for facilitating effective communication, coordinating project progress, and offering valuable support to ensure the smooth completion of the project.

## 1 Abstract

Against the backdrop of digital transformation in the catering industry, traditional static menus in campus and corporate canteens struggle to adapt to dynamic demands: they fail to display real-time dish availability and allergen information, nor meet personalized dietary needs, leading to prominent information discrepancies and food waste.

To address these pain points, this project develops the AI-Powered Personalized Menu —an intelligent canteen assistant system designed to fill the gap of low-cost intelligent solutions for canteen scenarios. Centered on a Raspberry Pi 4B, the system integrates hardware (camera, RFID reader, microphone) and multimodal large language model (MLLM) solutions including GLM-4.5V/DeepSeek-V3.2 models, enabling core functions such as dish recognition, personalized recommendations, and intelligent interaction through voice input and image recognition, while automatically optimizing recommendation performance.

For data management and device monitoring, the system adopts MongoDB for data storage and ThingsBoard for real-time device supervision, with a Web terminal supporting dish management and data analysis. Tests show the system achieves a dish recognition accuracy of over 95%, providing canteens with a cost-effective and highly adaptable solution, while offering users personalized recommendations and convenient dish information queries.

## 2 Introduction

Against the backdrop of the catering industry being reshaped by digital technologies, campus and corporate canteens—as centralized meal service scenarios—confront the tension between diverse demands and standardized services. Traditional canteens’ static menus suffer from three core drawbacks: First, they fail to update real-time information on dish availability, calorie content, and allergens, making it difficult to meet special dietary needs (such as diabetic diets or vegetarianism); second, information discrepancies in manual ordering result in mismatches between dishes and user expectations, indirectly causing food waste; third, the time cost of meal selection decisions is excessively high.

Existing solutions, such as smart large screens and online ordering mini-programs, only fulfill basic functions like information display or order submission, lacking personalized recommendation and multimodal interaction capabilities. For instance, the smart large screens in our campus canteen can merely show sales status, without providing dish details or customized suggestions.

To address these pain points, this project develops the AI-Powered Personalized Menu system. It integrates hardware (including Raspberry Pi 4B, ultrasonic sensors, and RFID sensors), AI models, MongoDB database, and the ThingsBoard platform, forming a full-link architecture of “hardware collection - edge computing - cloud management.” Its core objectives include:

- Reducing user operation barriers through multimodal interactions (voice, touch, RFID, etc.);

- Analyzing dish information such as ingredients and calorie content via image recognition, and delivering personalized dish recommendations by combining users’ needs, preferences, and historical order data;

- Collecting device data and user behaviors in real time to support the optimization of canteen operations;

- Achieving high availability with low-cost hardware, which is adaptable to both campus and corporate canteen scenarios.

## 3 Motivation and Literature Survey

### 3.1 Current Status of the AI Market and Technology Development

According to the latest market research, the global catering AI market is experiencing rapid growth and is projected to reach 4.9 billion US dollars by 2028, emerging as a core driver for industry efficiency and service upgrading (Eser, 2025). Domestically, China’s smart restaurant market has already hit 150 billion yuan in 2024; as a key component, smart ordering systems are expected to grow to 300 billion yuan by 2025 (China Industry Research Network \[CIR.cn\], 2025a).

Amid this growth trend, traditional catering faces an urgent challenge: adapting to precise service demands. The number of people with special dietary needs is expanding—including diverse restrictions stemming from health management (e.g., diabetes \[CIR.cn, 2025b\], obesity \[China Industry Research Network \[ChinaIRN.com\], 2025\]), food safety requirements (e.g., food allergies \[Forero Molina et al., 2025\]), and cultural/religious preferences (e.g., vegetarianism, halal diets). There is an urgent need for intelligent recommendation systems to address these needs.

In the segmented market, China’s over 3,000 universities, 40 million college students, and more than 100,000 corporate canteens provide broad application prospects for our system (Wang et al., 2025).

Currently, the application of AI technology in the catering industry has shown explosive growth. 34% of catering operators have adopted AI technologies (Restaurant News Resource, 2025), and the algorithmic layer boasts numerous mature and high-performance models:

- Food and restaurant recommendation models using hybrid filtering mechanisms have achieved an accuracy rate of 85.9% (Melese, 2021);

- The MenuAI system has reached a recommendation accuracy of 77.2%-99.5% through multimodal fusion technology (Ju et al., 2022), providing valuable technical references for our project.

### 3.2 Pain Points of Canteen Scenarios and Product Analysis

Through on-site research conducted by our team in the canteens and restaurants of our university and nearby institutions of higher education, it has been found that as a special scenario for centralized meal service, canteens have distinct characteristics and needs vastly different from those of commercial restaurants.

- **Insufficient demand adaptation:** Canteens have a fixed user base and concentrated dining times, yet diverse needs (e.g., fitness enthusiasts prefer clean-eating; ethnic minority students choose halal diets) (Zhou, 2024). Existing systems lack detailed dish introductions and personalized recommendations.

- **Asynchronous management issues:** Canteens need to manage multiple devices (e.g., campus card/Alipay payment systems), with varying dishes/supplies across vendors. Customers cannot record preferences or view order history, leading to no collaborative data feedback for vendors (CIR.cn, 2025c).

- **Severe cost-performance mismatch:** Market research shows obvious technology stratification—high-end commercial systems are too costly for budget-constrained canteens, while low-cost options have rudimentary, impractical functions.

| Product | Images | Key Features | Price Range | Applicable Scenarios |
|:--:|:--:|:--:|:--:|:--:|
| Oracle MICROS Simphony | ![](media/image2.avif) | Fully functional supporting voice ordering intelligent recommendation and data analysis | 500,000-2,000,000 CNY | Large chain restaurants |
| Meituan Intelligent Ordering System | ![](media/image3.avif) | Supports basic recommendation, member management, and marketing analysis | 150,000-300,000 CNY | Medium-sized restaurants |
| Zhi Zhanggui | ![](media/image4.avif) | Integrated Store Operations QR code ordering/payment | 5,000-10,000 CNY | Self-operated stores |
| Smart Large Screen | ![](media/image5.avif) | Real-time display of dish inventory/queuing, no touch interaction support | 30,000-80,000 CNY | cafeterias |
| AI-Powered Personalized Menu | ![](media/image6.avif) | Low cost, customizable, flexible functions | 1118 CNY | cafeterias |

Table 1 Comparison of Catering Intelligent Products

For school and corporate canteens with limited budgets, high-end commercial systems (e.g., Oracle MICROS Simphony, Meituan) involve high deployment and maintenance costs, making them unsuitable for budget-constrained canteens; low-cost systems have rudimentary functions and lack practical value (CIR.cn, 2025c).

## 4 Research Design

Based on smart canteen scenario demands and technical feasibility, this project adopts an iterative incremental approach with phased development and testing. Below is the overall architecture, integrating low-cost IoT hardware, IoT platform ThingsBoard, MongoDB database, and the intelligent system to cover the full lifecycle from perception, control, and interaction to storage.

![](media/image7.avif)

*Figure 1 AI-Powered Personalized Menu project’s overall architecture*

### 4.1 Hardware

This project's hardware system uses the Raspberry Pi 4B as the edge computing and control core, integrates sensors and actuators via a star topology, and is housed in a canteen pickup counter-adapted modular enclosure with all power and sensor wires concealed inside (as shown in the figure).

It comprises two key parts: a core control unit and interaction modules. The core control unit, equipped with the Raspberry Pi 4B and aided by a USB-to-TTL adapter board for screen support, handles system-wide command scheduling, data processing, and device coordination. The interaction modules encompass sensing devices (USB noise-canceling microphone, PCR532 RFID module, OpenMV4 H7 Plus smart camera, HC-SR04 ultrasonic ranger) and actuators (touchscreen, four-sided single speaker).

All peripherals connect stably via the Raspberry Pi's GPIO pins, USB 3.0, and CSI interfaces, seamlessly linking the workflow: "voice/touch interaction — dish image capture — user identification — operational voice feedback".

![](media/image8.avif)

*Figure 2 Physical hardware layout*

#### 4.2.1 Raspberry Pi 4B

![](media/image9.avif)

*Figure 3 Raspberry Pi 4B*

The Raspberry Pi 4B serves as the system hub, with computing power tailored to real-time multi-tasking requirements, full coverage of various interfaces that reduces deployment complexity, controllable costs suitable for bulk deployment, a mature software ecosystem fully compatible with dependencies like OpenCV and pymongo, and support for edge-side lightweight model deployment such as Vosk, making it an ideal core control unit.

It mainly undertakes the following tasks:

① Driving peripherals: The Python application running on the Raspberry Pi executes hardware drivers, handles direct user interaction, and enables collaborative work of devices including touchscreens, microphones, and RFID readers;

② Local AI deployment: Adopts the Vosk engine for on-device speech-to-text (STT), processing wake words and basic commands without internet connectivity with extremely low response latency while protecting user voice privacy; it uses Microsoft Edge's free online TTS service (EdgeTTS) to generate high-quality, natural voice feedback, which is more natural than traditional offline TTS and avoids the high costs associated with third-party cloud-based TTS services—relying on Edge's ecosystem to achieve lower service invocation costs without extra fees for paid TTS interfaces.

③ Model scheduling: Transmits dish images to the GLM-4.5V multimodal model and voice commands to the DeepSeek-V3.2 model, completing dish recognition and user intent parsing;

④ Data synchronization: Interacts with the database via the MongoDB client to store dish information, user preferences, and interaction logs, supporting data statistics and analysis on the web backend.

#### 4.2.2 TJC8048X543_011C_I LCD Touch-screen

![](media/image10.avif)

*Figure 4 LCD Touch-screen, X5 Series, 4.3-inch capacitive touch screen, resolution: 800×480*

As the core user interaction interface, the touch screen, compared with the LCD1602 liquid crystal display module, supports UI animations and custom interfaces, and can clearly display the required information: dish analysis (name, calories, allergens), recommended combinations, user preferences, and today's menu. It also supports touch operations (such as "speak" and "switch functions").

| ![](media/image11.avif) | ![](media/image12.avif) |
| :---: | :---: |
| *Component a Touch operations for functions* | *Component b Enter Password* |
| ![](media/image13.avif) | ![](media/image14.avif) |
| *Component c Display AI-analyzed dish information* | *Component d Tap to use voice interaction* |
*Figure 5 Basic Functions of the touch screen*

#### 4.2.3 USB to TTL Adapter Board

![](media/image15.avif)

*Figure 6 USB to TTL adapter board for serial port LCD screen upper computer power board*

This module integrates both power supply and communication adaptation functions: it not only provides stable 5V power for the touch screen to avoid black screens, communication interruptions, or display abnormalities caused by voltage fluctuations, but also realizes bidirectional conversion between UART serial signals and USB signals, ensuring the stable transmission of touch commands and display data (such as recommended list updates).

#### 4.2.4 PCR532 Radio Frequency Identification Module

![](media/image16.avif)

*Figure 7 PCR532 Radio Frequency Identification Module*

This module balances practicality and cost-effectiveness, supporting the reading of 13.56MHz high-frequency RFID tags (campus/enterprise canteen meal cards) to quickly retrieve the user's unique UID. Once the UID is received, the Raspberry Pi looks up the user’s profile and, in registered user mode, automatically loads personalized dietary preferences (e.g., "low sugar", "vegetarian", or "nut allergies") from MongoDB to tailor meal suggestions. In guest mode, it provides anonymous recommendations based on popular dishes and balanced nutritional combinations.

#### 4.2.5 USB Desktop Microphone 

![](media/image17.avif)

*Figure 8 Microphone*

The USB microphone captures user voice input, which is converted into text commands via the locally deployed Vosk offline speech recognition engine, supporting natural language question-answering.

#### 4.2.6 OpenMV4 H7 Plus Smart Camera

![](media/image18.avif)

*Figure 9 OpenMV4 H7 Plus Smart Camera*

Although this camera has a relatively high unit price, it boasts powerful computing capability, is compatible with OpenCV IDE, supports Python programming, and requires no secondary development for its driver logic; compact in design, it supports direct connection to the Raspberry Pi, greatly facilitating development.

Featuring a built-in 480MHz ARM Cortex-M7 core, it can independently complete image denoising and exposure adjustment for plates and dishes (preprocessing time ≤ 100ms), and only transmits optimized images to the Raspberry Pi to offload computing power. Meanwhile, it collaborates with the GLM-4.5V multimodal model to achieve accurate identification of dish names, categories, calories, allergens, and recommended combinations.

#### 4.2.7 Four Sided Single Speaker

![](media/image19.avif)

*Figure 10 Speaker*

This speaker model supports volume adjustment between 50-90dB to adapt to varying noise levels in the cafeteria throughout different times of the day.

It receives commands from the Raspberry Pi, generates natural voice feedback via the EdgeTTS engine, and, in conjunction with speech synthesis logic, conveys operational results (e.g., “Identification successful”) , operational guidance (e.g., “Please swipe your card to log in”), and recommendation messages (e.g., “Three low-fat dishes recommended for you”). This reduces the barrier to touchscreen operation and supports the “optimized alert tones” objective.

#### 4.2.8 HC-SR04 Ultrasonic Distance Measurement Module

![](media/image20.avif)

*Figure 11 Ultrasonic Sensor*

This module supports energy-saving control where the system automatically wakes up when a user approaches and enters standby mode automatically when the user leaves. With a detection range of 2-400cm, it triggers the system to wake up (activating the camera, RFID, and touchscreen) when the user enters the 30cm range, and the system automatically switches to standby mode 5 seconds after the user departs.

#### 4.2.9 Wiring 

The overall wiring design of this project adheres to the principles of "classified wiring + anti-interference + easy maintenance + safety and stability". It connects the Raspberry Pi to the ultrasonic sensor module via IDC flat cables and Dupont wires, and links the Raspberry Pi to other hardware through USB, Type-C interfaces, and other connections.

This achieves stable and convenient connection of all hardware modules, ensures the safety of data transmission and power supply, and facilitates later troubleshooting and hardware upgrades.

Additionally, all connections are encapsulated in the case to guarantee a neat and aesthetic appearance, while protecting them from the canteen environment and contact collisions.

| ![](media/image21.avif) | ![](media/image22.avif) |
| :---: | :---: |
| *Figure 12 Connecting the Raspberry Pi to Various Hardware* | *Figure 13 Connection between the touchscreen and Raspberry Pi via the Adapter Board* |

| ![](media/image23.avif) | ![](media/image24.avif) |
| :---: | :---: |
| *Component a Front View* | *Component b Side View* |

*Figure 14 Overall Connections*

Table 2 The Prices of each hardware
|          Product           |    Price     |
|:--------------------------:|:------------:|
| Raspberry Pi 4 Develop Set |   534 CNY    |
|     Ultrasonic Sensor      |              |
|      LCD Touch-screen      |   158 CNY    |
|  USB to TTL Adapter Board  |              |
|        RFID Module         |   34.2 CNY   |
|        Smart Camera        |   377 CNY    |
|          Speaker           |    14 CNY    |
|           Total            | **1118 CNY** |



### 4.3 IoT Platform

#### 4.3.1 Comparison of Mainstream IoT Platforms

Selection of IoT Platform for the Smart Canteen Multimodal Dish Recommendation System Centered on the core requirements of “low-cost adaptability, scenario-based integration, and easy bulk deployment,” the platform comparison evaluated the compatibility and limitations of mainstream platforms. Ultimately, ThingsBoard was selected as the core IoT platform. The following outlines the platform comparison and detailed design:

Table 3 Comparison of Mainstream IoT Platforms

| Comparison Dimension | ThingsBoard (Selected) | Azure IoT Hub | AWS IoT Core | OpenRemote & Tuya | Blynk |
|---------------------|----------------------|--------------|-------------|------------------|-------|
| **Cost and Usage Restrictions** | Free community edition; No restrictions on the number of devices or data volume; No additional costs for bulk deployment; | Pay-as-you-go pricing model with complex billing; The free edition only supports proof of concept; | Billed by message volume and rules; High implicit costs for small-scale canteen deployments | The free edition has limitations on functions and device quantity; Restricted data upload frequency; | The free edition supports a limited number of devices, which cannot meet the needs of multi-hardware deployment |
| **Hardware Adaptation** | Supports multiple professional sensor hardware; Allows direct configuration of exclusive telemetry items | Requires deep integration with the Azure ecosystem; Cannot directly adapt to single canteen hardware for HTTPS upload; | HTTPS upload for canteen hardware requires additional development and adaptation; High integration complexity | Supports industrial-grade hardware; There is no native adaptation, requiring secondary development and integration; | Only supports consumer-grade devices with poor hardware compatibility; There is no custom integration interface |
| **Device Management Capability** | Supports device grouping by canteen food pickup areas for easy bulk operation and maintenance; Supports bulk access of 10-100 Raspberry Pi devices | Needs to be associated with Azure ecosystem services; Device grouping requires collaboration with Azure AD permission control | Device management relies on IAM permissions with complex configuration | No device grouping function, making it impossible to classify and manage devices in multiple canteen areas | Limited device management capabilities; Only supporting single-device status checking and basic control |
| **Visualization** | "One-stop visualization" after data upload; Can directly generate canteen-specific dashboards (e.g., dish recognition, user interaction, device status) | Requires additional integration with Azure Monitor workbooks; Supports custom dashboard templates, but the configuration process is cumbersome | Visualization needs manual configuration with no one-stop linkage capability; Data display requires collaboration with AWS CloudWatch; | Provides custom dashboard and Insights panel builders, supporting real-time data visualization; But focus on industrial indicators | Simple visualization functions; Only supporting basic data value display without chart analysis and trend statistics |
| **Scenario Adaptation & Scalability** | Adaptable to high-footfall scenarios in student/enterprise canteens, supporting multi-device and multi-user concurrency; Suitable for small-to-medium scale deployment of 10-100 devices | Suitable for complex scenarios in large enterprises with redundant functions; multi-area deployment requires additional configuration of Azure regional nodes, resulting in high costs | Optimized for massive devices, with insufficient scalability and flexibility in single canteen scenarios; complex configuration that is difficult to adjust; | Suitable for smart home, smart city, and industrial automation scenarios with strong scalability but poor adaptation to canteen scenarios | Suitable for small personal projects, unable to support multi-device and multi-user concurrency; with extremely poor scalability and no scenario-specific expansion capabilities |

Therefore, we selected ThingsBoard as the IoT platform for our smart cafeteria system because:

- **Cost-effective:** The free community edition imposes no limits on device count or data upload volume, while fully meeting cafeteria requirements. Compared to Azure (paid with redundant costs), Tuya (free version with numerous restrictions), and Blynk (insufficient device capacity), it perfectly aligns with the low-cost budgets of student/corporate cafeterias.

- **High Scenario Compatibility:** Supports HTTPS data uploads from specialized cafeteria hardware like RFID readers and cameras. Handles multi-user concurrent interactions while enabling device grouping by cafeteria pickup zones, aligning with regionalized operational needs.

- **Lightweight Deployment & Compatibility:** Requires no complex ecosystem integration or additional development. Lightweight deployment directly supports cafeteria hardware (e.g., OpenMV cameras, HC-SR04 sensors). Native HTTPS protocol support eliminates redundancy and adaptation costs associated with platforms like Azure (heavyweight deployment) and OpenRemote (poor compatibility).

- **Functional Adaptability:** After data upload, “one-stop visualization” enables direct generation of cafeteria-specific dashboards for dish recognition, user interactions, and device status. Supports custom telemetry metrics (e.g., dish calorie counts, recognition confidence levels) and simplified alert rules (e.g., user dwell time overshoot, low recognition confidence), fulfilling cafeteria operational monitoring needs without additional configuration.

#### 4.3.2 ThingsBoard Actual Deployment Functionality Design

As the IoT hub of the system, ThingsBoard has completed the HTTPS access and data management of canteen hardware, with core functions aligning with the actual interface:

1.  **Device Management and Connection**

The current system has stably connected 4 types of canteen hardware, including \`rfid reader\` (RFID identification module), \`microphone\` (voice module), \`camera\` (dish recognition camera), and \`ultrasonic-sensor\` (human presence sensor).

![](media/image25.avif)

*Figure 15 Master Equipment Control*

Each piece of hardware is assigned a unique device token. The Raspberry Pi sends POST requests to ThingsBoard via the HTTPS protocol to upload hardware-specific data in a targeted manner: such as the \`uid\` of RFID, \`dish name\` /\`confidence\` of the camera, and \`distance\` /\`presence\` of the ultrasonic sensor.

| ![](media/image26.avif) | ![](media/image27.avif) |
| :---: | :---: |
| *Figure 16 Device of RFID Reader* | *Figure 17 Device of Microphone* |
| ![](media/image28.avif) | ![](media/image29.avif) |
| *Figure 18 Device of Camera* | *Figure 19 Device of Ultrasonic Sensor* |

ThingsBoard supports reconnection upon disconnection and message caching mechanisms in this system, which can adapt to network fluctuations during peak hours in the canteen and avoid the loss of key data such as user card-swiping records and dish recognition results.

2.  **Telemetry and Alarms**

In response to canteen operation needs, 2 precise alarm rules have been configured for core hardware:

- User Approach: When the \`presence\` status of the ultrasonic sensor remains \`true\` (user present), an "people passby" alarm is triggered;

![](media/image30.avif)

*Figure 20 Alarm Rule1：People Passby*

- Low Recognition Confidence: When the \`confidence\` obtained from AI model recognition of photos uploaded by the camera is ＜ 0.8, an "dish pending manual verification" alarm is triggered.

![](media/image31.avif)

*Figure 21 Alarm Rule2：Dish Enter in Low Confidence*

3.  **Visualization Dashboard**

A customized dashboard adapted to canteen operation and maintenance has been built on the interface, with core components as follows:

- User Usage and Transcript Result: Records the time and content of user interaction operations such as RFID card-swiping \`uid\` and voice query commands;

- Distance of People: Uses a line chart to show the trend of distance between users and the device collected by the ultrasonic sensor;

- The dishes history: Counts the list of recently recognized dishes to help administrators grasp popular dish types.

- Latest Recorded Dish: Displays the name of the most recently recognized dish (e.g., "Shredded Pork with Preserved Mustard Greens"), calorie content, and recognition confidence (with \`confidence = 0.85\` on the interface);

![](media/image32.avif)

*Figure 22 Master Control Panel*

4.  **Data Linkage**

After receiving the structured data uploaded via HTTPS (including timestamp, device ID, sensor type, and data value, such as the dish data corresponding to "2025-12-17 11:20" on the interface), ThingsBoard directly synchronizes it to the MongoDB database through built-in forwarding rules, without intermediate processing steps.

The synchronized data can support the core analysis of the Web backend: for example, counting the frequency of dish recognition based on \`The dishes history\`, and counting hardware fault status based on device status data.

#### 4.3.3 Web Application- Ginseng Menu AI Admin Panel

As the management and data analysis hub of the intelligent canteen multimodal dish recommendation system, the self-developed Web application of this project adopts a separated front-end and back-end architecture and is developed based on the NestJS (back-end) + Vue (front-end) technology stack. It undertakes core responsibilities such as canteen operation management, device data visualization, and user behavior analysis.

#### 4.3.4 Architecture and Code Structure

The Web application code is centralized in the \`src_web\` directory, divided into two sub-modules—backend and frontend—with clear responsibilities:

1.  **Backend (src_web/backend)**

Built on NestJS, the core logic is located in the \`src\` directory:

- data-insight: Bears the business logic of the data insight dashboard and provides statistical analysis interfaces;

- dishes: Maintains data models and CRUD (Create, Read, Update, Delete) APIs for dish information (name, category, nutritional data);

- interaction-logs: Handles log storage and querying for user interaction behaviors (e.g., voice queries, RFID card swipes);

- users: Manages basic user information and dietary preferences (e.g., vegetarian, low-fat, allergens);

- user-dishes: Records users' meal selection history to support the analysis of dietary preference trends;

Meanwhile, it encapsulates business logic and AI model calls through the \`services\` layer, enabling persistent interaction with MongoDB and device data linkage with ThingsBoard.

![](media/image33.avif)

*Figure 23 Backend fo the web application*

2.  **Frontend (src_web/frontend)**

Built on Vue, the core logic is located in the \`src\` directory:

- layouts: Uniformly manages page layouts (e.g., top navigation bar, sidebar);

- router: Configures page routing and associates functional modules such as Dashboard and Users;

- services: Encapsulates back-end API requests to realize data interaction between the front-end and back-end;

- views: Corresponding to various functional pages (e.g., Dashboard, User Management Page), it undertakes page rendering and interaction logic.

![](media/image34.avif)

*Figure 24 Frontend of the web application*

#### 4.3.5 Core Functional Modules

The "Ginseng Menu AI Admin Panel" provides 5 functional modules covering the entire canteen operation process:

1.  **Dashboard**

As the operation overview page, it integrates multi-dimensional statistics and intelligent analysis:

- Statistical Cards: Display the total number of registered users, number of dishes of the day, number of user interactions, and number of daily active users, presenting the operation baseline intuitively;

- Recent Activity Logs: Show system events in real time (e.g., successful/failed dish recognition) for quick identification of abnormalities;

- Popular Dishes Ranking: Count the selection frequency of popular dishes on the day/historically to assist in adjusting dish supply;

- AI Operation Analysis: Automatically analyze user interactions and consumption conversion (e.g., "4 active users generated 73 interactions but only selected 2 dishes"), and output optimization suggestions such as promotions and highlighting popular dishes.

![](media/image35.avif)

*Figure 25 Dashboard*

2.  **Users**

Enables full-lifecycle management of user information and dietary preferences:

- Maintain basic user information (UID, creation/active time);

- Configure dietary restrictions (vegetarian, low-fat), preferred cuisines, and allergens, and synchronize them to edge nodes to support personalized recommendations;

- Support viewing and editing of user information, adapting to the dynamic update needs of campus/enterprise canteens.

![](media/image36.avif)

*Figure 26 Users*

3.  **Dishes**

Responsible for the maintenance of the canteen dish library:

- Manage core dish information: name, category (vegetarian/main dish, etc.), and nutritional data (calories, protein, etc.);

- Support adding, editing, and deleting dishes to ensure the dish library is consistent with actual supply;

- Synchronize dish information to the Raspberry Pi, providing a data foundation for dish recognition and recommendations on front-end devices.

![](media/image37.avif)

*Figure 27 Dishes*

4.  **User Dishes (User Meal Selection Records)**

Records and manages users' meal selection behaviors:

- Associate users with meal selection records by UID, and display dish names and meal selection times;

- Support record deletion to clean up invalid data;

- Meal selection records serve as the core data source for analyzing users' dietary preferences, supporting the optimization of recommendation models.

![](media/image38.avif)

*Figure 28 User Dishes*

5.  **Interaction Logs**

Comprehensively traces interaction behaviors between users and the system:

- Cover operations such as voice input, dish recommendation, and plate analysis, and record interaction types, modules, and timestamps;

- Support filtering logs by time range, as well as viewing details or deleting logs;

- Assist administrators in locating interaction anomalies and optimizing user experience.

![](media/image39.avif)

*Figure 29 Interaction Logs*

### 4.4 Prototype Iterations

The prototype iteration for this project is divided into three versions, progressing from single-module functionality validation to a finished prototype suitable for cafeteria scenarios. The core focus revolves around hardware integration, functional interconnection testing, and scenario adaptation:

#### 4.4.1 Initial Testing and Version 1

Version 1 focused primarily on the independent functional verification of single modules, covering 6 types of hardware: screens, RFID reader sensors, ultrasonic sensors, microphones, speakers, and cameras. The basic functions of each module worked properly: for example, the RFID sensor could read card UIDs successfully, the microphone could recognize voice commands (e.g., "order some pizza"), the speaker could output TTS voice prompts, and the ultrasonic sensor could stably detect distances.

![](media/image40.avif)

*Figure 30 Testing module on GitHub*

![](media/image41.avif)

*Figure 31 Implementation of Each Test Module*

#### 4.4.2 Version 2

Version 2 mainly completed the physical integration of hardware and cross-module functional joint debugging, realizing data intercommunication between multiple modules. It successfully achieved dish recognition (e.g., recognizing "Stir-fried Pork with Preserved Mustard Greens") and output personalized recommendations, while also preliminarily verifying the feasibility of interaction logic.

![](media/image42.avif)

*Figure 32 Physical integration of hardware and debugging of basic functions*

However, only basic hardware connection and layout were implemented, with loose and messy wiring that easily caused poor contact. In terms of algorithms, there were large fluctuations in dish recognition confidence, requiring optimization of wiring standards and recognition algorithm parameters.

![](media/image43.avif)

*Figure 33 Preliminary Algorithm Implementation*

![](media/image46.avif)

*Figure 34 Initial hardware connections*

#### 4.4.3 Version 3 (Final Prototype)

The final version completed prototype encapsulation, wiring standardization, and full-function verification for actual canteen scenarios, covering dimensions such as appearance, internal structure, and hardware stability.

- Hardware Encapsulation: A box-type encapsulation was adopted to integrate hardware including screens, cameras, and microphones, adapting to the deployment scenario of canteen food pickup counters.

| ![](media/image45.avif) | ![](media/image47.avif) |
| :---: | :---: |
| *Component a Front View* | *Component b Inside the box* |

*Figure 35 Final Project Version*

- Wiring Optimization: Power/signal lines were classified and organized, and encapsulated inside the box to ensure the appearance was neat and tidy, while also reducing the issue of poor contact caused by accidental collisions in the environment.

| ![](media/image48.avif) | ![](media/image49.avif) |
| :---: | :---: |
| *Component e Front View* | *Component f Side View* |

*Figure 36 Wiring*

- Full-Function Verification: In a simulated canteen environment, the entire process of "user wake-up → identity recognition → dish recognition → voice recommendation" operated stably, and the calling of AI models was realized, meeting the actual usage needs of the scenario.

![](media/image51.avif)

*Figure 37 Final feature implementation on GitHub*

### 4.5 Protocols Used for Each Stage 

The device communication and data transmission of this intelligent canteen multimodal dish recommendation system primarily rely on two core protocols—WiFi and HTTPS. These two protocols work together to build a communication foundation of "stable connection + secure transmission," fully adapting to the device networking and data interaction needs of canteen scenarios.

#### 4.5.1 WiFi Protocol 

As the wireless communication foundation of the system, the WiFi protocol adopts the 802.11n/ac standard and operates in the 2.4GHz frequency band, establishing a reliable connection channel between front-end hardware and the network layer.

1.  Core Functions:

Enables wireless networking for hardware devices such as Raspberry Pi, RFID readers, cameras, and ultrasonic sensors; supports devices to connect to the canteen's local area network (LAN) or the Internet to complete data uploads and command reception.

2.  Project Application:

- The Raspberry Pi connects to the canteen router via WiFi to obtain network access rights, laying the network foundation for subsequent data interaction with ThingsBoard and MongoDB.

- Supports concurrent connections of multiple devices, adapting to scenarios where multiple hardware units operate simultaneously in the canteen's food pickup area. It also features an automatic reconnection mechanism to handle potential signal fluctuations in the canteen environment.

- Cooperates with the WPA2 security mechanism to encrypt communication between devices and the router using a Pre-Shared Key (PSK), preventing unauthorized device access or signal eavesdropping.

3.  Technical Advantages:

Flexible deployment without wiring, adapting to the dynamic layout of canteen food pickup counters; transmission rate meets the real-time transmission needs of sensor data (e.g., images, voice, recognition results); supports simultaneous access of multiple devices, with strong scalability.

#### 4.5.2 HTTPS Protocol 

The HTTPS protocol (HTTP over TLS), as a security guarantee for data transmission, is based on the TLS 1.2/1.3 standard. It addresses the risks of eavesdropping, tampering, and identity forgery in data transmission through a collaborative mechanism of "asymmetric encryption + symmetric encryption + digital certificates."

1.  Core Functions:

Provides end-to-end encryption for all cross-network data transmission in the system, ensuring communication security between devices and platforms, as well as between platforms and databases.

2.  Project Application:

- The Raspberry Pi sends POST requests to ThingsBoard via the HTTPS protocol, uploading sensitive information such as RFID card-swiping data, dish recognition results (name, confidence), and ultrasonic distance. During transmission, data is encrypted using AES symmetric encryption, and only the receiver can decrypt it.

- All data interactions between the Web application and MongoDB/ThingsBoard are implemented via HTTPS, including queries and synchronization of core data such as user dietary preferences, meal selection records, and device status.

- Certificates issued by a trusted Certificate Authority (CA) are used to verify the identity of both communication parties, preventing man-in-the-middle attacks and ensuring the Raspberry Pi connects to a legitimate ThingsBoard platform and the Web application accesses an authorized database.

3.  Technical Advantages:

- Confidentiality: Data is encrypted throughout transmission; even if intercepted, the readable content cannot be decrypted, protecting user privacy and core system data.

- Integrity: Data is verified using a Message Authentication Code (MAC); any tampering can be detected immediately, ensuring the accuracy of dish recognition results, user interaction records, and other data.

- Compliance: Complies with the encryption requirements of the Cybersecurity Law of the People's Republic of China and adapts to the security management standards of campus/enterprise canteens.

### 4.6 Data Collection

This system utilizes MongoDB as its core data storage engine, designed to accommodate the diverse storage requirements of unstructured and semi-structured data in cafeteria environments. It supports flexible field expansion to align with the rapid iteration demands of the system's business operations.

Based on canteen operation and system functional requirements, 5 core data collections are divided in MongoDB:

#### 4.6.1 \`dishes\` Collection: Basic Dish Information Repository 

This collection stores comprehensive basic information and nutritional data of all dishes in the canteen, including fields such as \`\_id\` (unique identifier for dishes), \`name\` (dish name), \`category\`, \`timestamp\` (entry/update time), \`calories\`, \`nutrition\`, \`cost\`, and \`sales_volume\`.

![](media/image52.avif)

*Figure 38 \`dishes\` Collection*

**Data Collection and Analysis:**

After the front-end camera recognizes dishes using the GLM model, the recognition results are compared with the data in this collection to synchronously update dish recognition frequency and sales data.

This data serves as the core data support for personalized recommendations on front-end devices. In subsequent iterations, it will be combined with DeepSeek’s AI model to provide users with menu options, display detailed information such as ingredient components and calorie content, and simultaneously act as the basic data source for optimizing dish operation.

#### 4.6.2 \`logs\` Collection: System Operation Log Repository 

This collection records the operation status, error information, and operation events of each system module, including fields such as \`\_id\` (unique identifier for logs), \`timestamp\` (generation time), \`level\` (log level: INFO /WARNING /ERROR /CRITICAL), \`message\` (log content), \`module\` (affiliated module), \`device_id\` (associated hardware device ID), and \`error_code\`.

![](media/image53.avif)

*Figure 39 \`logs\` Collection*

**Data Collection and Analysis:**

Hardware devices such as Raspberry Pi and sensors upload operation logs in real time via WiFi and HTTPS, covering events such as device startup/shutdown, successful/failed data transmission, and sensor anomalies. This supports hardware health monitoring, fault troubleshooting, and system stability optimization.

Meanwhile, it provides the Web application and ThingsBoard with automatic recording of system events (e.g., API calls, data reading/writing, user operations) to enable visual operations.

#### 4.6.3 \`user_dishes\` Collection: User Meal Selection Record Repository

This collection associates users with their meal selection behaviors and stores users’ historical meal selection data, including fields such as \`\_id\` (unique identifier for records), \`uid\` (unique user identifier), \`dish_name\`, \`timestamp\` (meal selection time), \`dining_period\` (dining period: breakfast/lunch/dinner), and \`recommendation_source\` (system recommendation/independent selection).

![](media/image54.avif)

*Figure 40 \`user_dishes\` Collection*

**Data Collection and Analysis:**

After the RFID identifies the user’s identity (uid), the camera captures the selected dishes. Structured data is obtained after analysis by the AI model, and the system automatically associates and records the meal selection time and period.

It serves as the core data source for analyzing users’ dietary preferences, optimizing recommendation models, and improving dish combinations. In subsequent iterations, the system will combine users’ historical purchase records as preference basis to provide more accurate dish recommendations for users.

#### 4.6.4 \`user_interactions\` Collection: User Interaction Behavior Repository 

This collection records all interaction behaviors between users and the system, including fields such as \`\_id\` (unique identifier for interaction records), \`uid\` (unique user identifier), \`timestamp\` (interaction time), \`interaction_type\` (RFID card swiping/voice query/manual operation), \`message\` (interaction content), \`module\`, and \`response_time\`.

![](media/image55.avif)

*Figure 41 \`user_interactions\` Collection*

**Data Collection and Analysis:**

The system captures interactions through multiple channels: RFID readers record card-swiping behaviors, microphones collect voice commands, and touchscreens log manual operations—all data is synchronized to the collection in real time.

This data is used to analyze function usage frequency, identify interaction bottlenecks, and determine directions for user experience optimization.

#### 4.6.5 \`users\` Collection: User Information Repository 

This collection stores users’ basic information and dietary preferences, including fields such as \`\_id\` (unique identifier for users), \`uid\` (user business identifier), \`preferences\` (dietary preference document: dietary restrictions/allergens/flavor preferences), \`created_at\` (registration time), \`last_active\`, and \`dining_frequency\` (dining frequency: high/medium/low).

![](media/image56.avif)

*Figure 42 \`users\` Collection*

**Data Collection and Analysis:**

Users can complete automatic registration via their student ID cards. During voice interactions with the system, fields related to users’ special needs and preferences are captured and stored—this supports personalized dish recommendations and user hierarchical operation.

Meanwhile, based on data from the \`user_dishes\` and \`user_interactions\` collections, the system automatically updates users’ last active time and dining frequency labels.

#### 4.6.6 Data Collection for 1 week and testing

Our team completed testing within one workweek, conducting a total of 211 tests. As shown in the document screenshots, the \`timestamp\` field clearly records five consecutive days of test instances from December 1st to December 5th.

![](media/image57.avif)

*Figure 43 Data from 12-01 to 12-05*

![](media/image58.avif)

*Figure 44 Total number of testing*

## 5 Conclusion

This project addresses the pain points of digital transformation in campus and corporate cafeterias, successfully establishing a low-cost intelligent catering solution centered on the Raspberry Pi 4B and integrating AI models with IoT technology. By precisely segmenting five core data sets, the project achieves comprehensive data coverage across dish management, user services, and system monitoring. MongoDB's document-oriented storage perfectly accommodates unstructured data requirements, while deep integration with models like GLM-4.5V and DeepSeek-V3.2 ensures seamless coordination between hardware devices and software systems.

During testing, the team completed 211 systematic tests within one week. The timestamp field comprehensively documented the continuous testing process from December 1st to December 5th, demonstrating outstanding core metrics: dish recognition accuracy exceeded 95%, and dish capture success rate optimized from an initial 60% to 100%. The system demonstrated stable and reliable responsiveness, fully validating the solution's feasibility and practicality. Through multi-channel data collection and multidimensional analysis, the project achieved value transformation from data accumulation to decision support. It lowered user barriers through features like automatic registration via student ID cards, voice queries, and personalized recommendations, meeting diverse dining needs. Simultaneously, data-driven optimization streamlined cafeteria meal preparation, reducing food waste and labor costs, thereby enhancing both user experience and operational efficiency.

As a low-cost intelligent solution, this project effectively bridges the smart gap in cafeteria settings. Its replicable and scalable operational model provides a practical reference for digital upgrades in campus and corporate cafeterias, driving the transformation of traditional cafeterias from experience-driven to data-driven operations.

## 6 Limitations and Future work 

### 6.1 Limitations

The current system still faces several technical and application-level limitations:

Embodied intelligence-related technologies remain in their early stages of development. The system's core data processing primarily relies on structured data, with limited capabilities for analyzing unstructured data. Particularly in the complex environment of a cafeteria, real-time fusion of multimodal data and decision-making responses are constrained by algorithmic accuracy and computational power limitations.

While the existing recommendation mechanism incorporates user historical data and basic preferences, it has not yet fully integrated real-time contextual information. There is insufficient capture and quantification of dynamic features such as user facial expressions and dwell time in front of dishes, resulting in room for improvement in the dynamic adaptability and accuracy of recommendations.

The system currently focuses on core dish recognition and recommendation functions, lacking a closed-loop process from ordering to delivery. Its integration with embodied intelligence scenarios remains limited, failing to fully address the end-to-end operational needs of cafeterias.

### 6.2 Future Work

Future system upgrades will advance in two key directions: technological optimization and scenario expansion:

At the recommendation algorithm level, we will introduce multimodal context-aware models. By integrating real-time features such as facial expressions, dwell time, and selected dishes, we will construct a weighted combination of personalized preference scoring formulas. This approach balances the influence of users' historical baseline preferences with real-time interaction feedback, enabling a transition from static recommendations to dynamic adaptation.

![](media/image59.avif)

*Figure 45 Recommendation Algorithms*

For scenario integration, the system will be deeply integrated with embodied intelligence technology to develop an integrated food ordering and delivery robot. This will streamline the entire workflow—from order transmission and ingredient organization to meal preparation and delivery—enhancing the automation and intelligence of cafeteria operations.

## Reference

1.  Eser, A. (2025, May 30). AI in the restaurants industry statistics. Zipdo Education. <https://zipdo.co/ai-in-the-restaurants-industry-statistics/>

2.  China Industry Research Network (CIR.cn). (2025). Analysis and market prospect forecast report on China's smart restaurant industry (2025-2030)

3.  China Industry Research Network (CIR.cn). (2025). 2025-2031 report on the development status and prospect analysis of China's food intolerance products industry.

4.  China Industry Research Network (ChinaIRN.com). (2025, August). In-depth research and market trend forecast report on special medical purpose formula food market (2025-2030). <https://www.chinairn.com/userfiles/20250815/20250815164440385.pdf>

5.  Forero Molina, M. A., Kram, Y. E., & Lanser, B. J. (2025). The global burden of food allergy. Immunology and Allergy Clinics of North America, <https://doi.org/10.1016/j.iac.2025.04.002>

6.  Wang, L., Hong, J., & Peng, Z. (2025, May 28). Practice and planning thinking of smart catering construction in universities.

7.  Restaurant News Resource. (2025, January 30). Restaurant trends in 2025: AI, lower prices, and unique dining experiences. <https://www.restaurantnewsresource.com/restaurant-trends-in-2025-ai-lower-prices-and-unique-dining-experiences>

8.  Melese, A. (2021). Food and Restaurant Recommendation System Using Hybrid Filtering Mechanism.

9.  Ju, X., Lo, F. P. W., Qiu, J., Shi, P., Peng, J., & Lo, B. (2022, October 15). MenuAI: Restaurant food recommendation system via a transformer-based deep learning model \[Preprint\]. arXiv. <https://doi.org/10.48550/arXiv.2210.08266>

10. Zhou, J. L. (2024). Canteen dish recommendation system based on deep learning two-tower mode. Cnblogs. <https://www.cnblogs.com/zhoujialing11/articles/18899030>

11. China Industry Research Network (CIR.cn). (2025). Report on the development status and future trends of smart canteens in China (2025-2031)
