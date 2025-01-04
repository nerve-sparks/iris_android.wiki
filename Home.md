Here's a comprehensive GitHub Wiki page draft explaining how the IRIS-Android app works:

---

# How IRIS-Android Works

The IRIS-Android application is a powerful tool designed to seamlessly integrate local machine learning model execution with an intuitive Android interface. Below is an overview of its core functionality and architecture.

---

## **Core Components**

### **1. Data Storage**
- The app uses **Jetpack DataStore** for storing persistent data, such as the default model configuration.
- This ensures that user preferences, including the selected model, are retained across app launches.

---

### **2. Backend Integration**
- **LLAMA API**: The application integrates with [[LLama.cpp](https://github.com/ggerganov/llama.cpp)](https://github.com/ggerganov/llama.cpp) to leverage local machine learning models efficiently.
  - The LLAMA API is responsible for executing model inference on the device.
- **Native API Calls**:
  - The file `llama-android.cpp` contains the necessary C++ code, including **JNI (Java Native Interface) bindings**, enabling the Kotlin layer to interact with the LLAMA backend.

---

### **3. Kotlin-C++ Communication**
- The JNI bindings act as a bridge between Kotlin and the native C++ layer:
  - Kotlin components invoke functions defined in `llama-android.cpp`.
  - This ensures smooth communication between the Android app and the ML inference engine.

---

### **4. Application Architecture**
The app follows a modular and MVVM (Model-View-ViewModel) architecture. Below are the key components:

#### **LlamaAndroid.kt**
- The main Kotlin class responsible for initializing and managing interactions with the LLAMA API.
- Encapsulates logic to configure and execute model-related operations.

#### **MainViewModel**
- Acts as the intermediary between the UI and the underlying data or business logic.
- Manages the state of the application and handles operations like:
  - Updating the default model.
  - Triggering inference calls.
  - Interpreting responses from the LLAMA backend.

#### **MainActivity**
- The entry point of the application.
- Sets up the initial UI and connects the `MainViewModel` to the relevant UI components.

#### **UI Screens**
- The app provides an intuitive user interface for:
  - Selecting and managing models.
  - Viewing and interacting with results.
- Screens are built using **Jetpack Compose**, ensuring a modern, reactive UI experience.

---

## **Flow of Operations**

1. **Model Selection and Configuration**:
   - User selects or configures a model.
   - The configuration is saved in DataStore for persistence.

2. **Inference Execution**:
   - A user action triggers an inference request.
   - The request is sent from the `MainViewModel` to the `llama-android.cpp` layer via JNI.

3. **Backend Processing**:
   - The LLAMA backend processes the request.
   - Results are returned to the Kotlin layer through the JNI bindings.

4. **UI Update**:
   - The processed results are passed back to the `MainViewModel`.
   - The UI screens are updated in real time using the reactive Compose framework.

---

## **Project Structure**
Here’s a high-level directory and file structure:

```
├── src
│   ├── main
│   │   ├── cpp
│   │   │   ├── llama-android.cpp  // Contains JNI bindings
│   │   ├── java/com/nerve/sparks
│   │   │   ├── LlamaAndroid.kt    // Core logic for LLAMA integration
│   │   │   ├── MainViewModel.kt   // State management and logic
│   │   │   ├── MainActivity.kt    // Entry point for the app
│   │   │   ├── ui                 // UI screens and components
│   ├── datastore                  // Default model configuration
│
├── README.md
├── Documentation
│   ├── Setup.md                   // Setup instructions
│   ├── HowItWorks.md              // This document
│
```

---

## **Key Features**
1. **Local Model Execution**:
   - The app runs models locally using the LLAMA backend, ensuring privacy and performance.

2. **Seamless JNI Communication**:
   - JNI bindings allow efficient cross-language integration.

3. **Persistent Configurations**:
   - Default model settings are preserved across sessions with DataStore.

4. **Intuitive UI**:
   - Built using modern Android development tools (Jetpack Compose) for a fluid user experience.

---

For more details, refer to the [[Project Wiki](https://github.com/nerve-sparks/iris_android/wiki)](https://github.com/nerve-sparks/iris_android/wiki).

---

Let me know if you'd like any additional details or adjustments!