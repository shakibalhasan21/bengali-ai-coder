# Bengali AI Coder

## Overview

Bengali AI Coder is a voice-controlled code generation application that enables Bengali-speaking users to create code through voice commands. The system uses speech recognition to accept Bengali voice input, processes requests through Google's Gemini AI, and generates code in 10+ programming languages for various platforms including Android, iOS, websites, and APIs. The application provides a no-code interface with text-to-speech feedback in Bengali, making programming accessible to Bengali speakers without requiring manual coding.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Voice Recognition System
**Problem**: Enable Bengali-speaking users to interact with code generation through voice commands.

**Solution**: Implemented dual-layer voice system using Google Speech Recognition for Bengali language input (`bn-BD` locale) and pyttsx3 for text-to-speech output.

**Design Decisions**:
- Speech recognition with 8-10 second timeout to balance responsiveness and user input time
- Error handling for timeout, unknown speech, and network issues with Bengali feedback messages
- Voice speed set to 150 WPM for clear comprehension

**Pros**: Natural interaction for Bengali users, no keyboard required
**Cons**: Requires stable internet connection, microphone quality impacts recognition

### AI Code Generation Engine
**Problem**: Generate production-ready code from natural language Bengali commands.

**Solution**: Integration with Google Gemini Pro API for multilingual code generation.

**Design Decisions**:
- Uses `gemini-pro` model for code generation capabilities
- Prompts structured to request Bengali language responses
- API key stored in environment variables with fallback to user input
- Supports 10+ programming languages: PHP, HTML, CSS, JavaScript, Python, Java, C, C++, Kotlin, Swift

**Pros**: Powerful AI model, multi-language support, Bengali-aware responses
**Cons**: Requires API key management, dependent on external service availability

### Application Entry Points
**Problem**: Provide flexible deployment options for different user skill levels.

**Solution**: Multiple entry points with varying complexity levels.

**Architecture**:
- `main.py`: Class-based architecture with `BengaliAICoder` for structured development
- `simple_voice.py`: Procedural script for straightforward execution and debugging
- Platform-specific launchers: `start_windows.bat` and `start_mac_linux.sh` for automated setup

**Rationale**: Layered approach accommodates both beginners (simple script) and developers (class-based structure)

### Configuration Management
**Problem**: Manage application settings and supported features.

**Solution**: JSON-based configuration file (`config.json`) with centralized settings.

**Configuration Structure**:
- Language preference: Bangla
- Voice parameters: Speed, timeout
- Supported programming languages array
- Project type definitions (Android App, iOS App, Website, API, Backend)

**Pros**: Easy to modify without code changes, extensible for new languages
**Cons**: No validation layer for configuration values

### Error Handling Strategy
**Problem**: Gracefully handle voice recognition failures and API errors.

**Solution**: Multi-level exception handling with user-friendly Bengali error messages.

**Implementation**:
- `WaitTimeoutError`: Informs user of timeout with retry option
- `UnknownValueError`: Requests user to repeat unclear input
- `RequestError`: Notifies of internet connectivity issues
- Generic exception catching for unexpected errors

**Pros**: Clear user feedback, prevents application crashes
**Cons**: Some errors may require application restart

## External Dependencies

### Google Services
- **Google Speech Recognition API**: Converts Bengali voice input to text using `bn-BD` language model
- **Google Gemini Pro API**: Generates code from natural language requirements
- **Authentication**: Requires Gemini API key from https://aistudio.google.com/

### Python Packages
- **speechrecognition (3.10.0)**: Core library for voice input processing
- **pyttsx3 (2.90)**: Text-to-speech engine for Bengali voice output
- **google-generativeai (0.3.0)**: Official Gemini API client
- **pyaudio (0.2.11)**: Low-level audio interface for microphone access

### System Requirements
- **Python**: Version 3.8+ required
- **Microphone**: Hardware input device for voice commands
- **Internet Connection**: Required for speech recognition and AI API calls
- **Operating System**: Cross-platform support (Windows, Mac, Linux)

### Platform-Specific Dependencies
- Windows: Uses batch script for automated setup
- Mac/Linux: Uses shell script with execute permissions
- Audio drivers: Platform-specific audio system access for PyAudio
