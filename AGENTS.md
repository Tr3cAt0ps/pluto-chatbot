# Agent Development Log

This document tracks AI agent contributions to the Pluto Chatbot project.

## Overview

**Pluto Chatbot** is a voice-activated AI assistant designed for Raspberry Pi 4B. It combines speech recognition (Whisper), natural language understanding, and text-to-speech (Piper TTS) to create a conversational experience.

The project follows a modular, layered architecture where each component handles a specific part of the conversation pipeline.

---

## Project Architecture

The chatbot operates through a sequential pipeline:

1. **Audio Layer** - Captures voice input via USB microphone (Card 3)
2. **STT Layer** - Converts speech to text using OpenAI Whisper
3. **Intent Layer** - Detects user intent through keyword matching
4. **Scenario Layer** - Generates contextual responses
5. **Humanization Layer** - Makes responses sound more natural
6. **TTS Layer** - Converts text to speech using Piper TTS
7. **Audio Output** - Plays response through USB speakers

### Key Components

- **`main.py`** - Main controller orchestrating the entire pipeline
- **`audio_manager.py`** - Handles audio I/O with USB devices
- **`whisper_stt.py`** - Speech-to-text using Whisper models
- **`intent_detector.py`** - Keyword-based intent detection
- **`scenario_manager.py`** - Response generation and fun facts
- **`piper_tts.py`** - Text-to-speech synthesis
- **`humanizer.py`** - Post-processes text for natural speech

---

## Recent Changes

### November 2025

#### Initial Project Setup (Nov 15, 2025)
*Commit: `900c359` by nero*

Complete implementation of Pluto Chatbot with full functionality:

**Core Features Implemented:**
- Full voice assistant pipeline from audio capture to speech synthesis
- USB audio device configuration (Card 3) for Raspberry Pi 4B
- Whisper integration for accurate speech-to-text
- Piper TTS for natural voice output
- Intent detection system with greeting and fun fact scenarios
- Response humanization for more natural conversation flow

**Infrastructure:**
- Automated setup scripts (`setup.sh`, `setup_autostart.sh`)
- Virtual environment management with `run_pluto.sh`
- Comprehensive README with installation and usage instructions
- Audio testing utilities (`test_audio.sh`, `boost_mic.sh`)
- System verification tools (`verify_setup.sh`)
- Logging configuration for debugging
- Python package management via `requirements.txt`

**Data & Configuration:**
- YAML-based configuration system
- Fun facts database with 18 interesting facts
- Modular intent/keyword mapping
- Customizable response templates

**Quality of Life:**
- 3.5-second fixed recording duration (no silence detection complexity)
- Automatic fallback to fun facts on unclear input
- Graceful shutdown handling (Ctrl+C)
- Startup and shutdown messages
- Comprehensive error handling and logging

**Technical Decisions:**
- Chose keyword-based intent detection for simplicity and reliability
- Fixed recording duration to avoid silence detection issues
- Modular layer architecture for easy extension
- Configuration via YAML for non-technical customization
- USB audio (Card 3) for consistent hardware interface

---

## Development Patterns

### Architecture Philosophy

The project follows a **layered architecture** where each layer:
- Has a single, well-defined responsibility
- Communicates only with adjacent layers
- Can be tested and modified independently
- Logs its operations for debugging

### Code Organization

```
Layer Structure:
- Each layer in its own directory (audio_layer/, stt_layer/, etc.)
- __init__.py for clean imports
- Single class per layer handling all logic
- Configuration loaded from YAML
- Logging integrated throughout
```

### Extension Points

**Adding New Intents:**
1. Add keywords to `config/config.yaml`
2. Add response template to config
3. Implement handler in `scenario_manager.py`

**Changing Voice:**
1. Download new Piper model
2. Update model paths in config
3. Adjust voice parameters (speed, noise)

**Adding Fun Facts:**
- Simply append to `data/fun_facts.txt`
- One fact per line, supports comments (#)

---

## Technical Details

### Hardware Configuration

- **Platform:** Raspberry Pi 4B (4GB+ RAM recommended)
- **Audio:** USB Audio Device (Card 3)
- **Input:** USB microphone via audio adapter
- **Output:** Speakers/headphones via USB adapter

### Software Stack

- **Python:** 3.8+ with virtual environment
- **Speech Recognition:** OpenAI Whisper (tiny/base models recommended for Pi)
- **Text-to-Speech:** Rhasspy Piper
- **Audio Processing:** PortAudio, ALSA
- **Configuration:** PyYAML
- **Logging:** Python logging module

### Performance Optimizations

- Fixed 3.5-second recording windows (no VAD overhead)
- Smaller Whisper models for faster transcription
- Pre-loaded models to avoid startup delays
- Efficient audio buffer management
- Minimal dependencies

---

## Future Enhancement Opportunities

### Functionality
- Multi-turn conversations with context memory
- More intent types (weather, time, reminders, jokes)
- Custom wake word detection
- Volume and speed controls via voice
- Multi-language support

### Technical Improvements
- Voice activity detection (VAD) for dynamic recording
- Faster Whisper alternatives (Whisper.cpp, faster-whisper)
- GPU acceleration support
- Offline LLM integration for smarter responses
- Web interface for configuration

### User Experience
- Voice customization options
- User preference learning
- Response personalization
- Interactive setup wizard
- Mobile app integration

---

## Contribution Guidelines

When extending this project:

1. **Maintain Layer Separation** - Don't cross layer boundaries inappropriately
2. **Log Important Operations** - Use the logging module consistently
3. **Update Configuration** - Add new settings to `config.yaml`
4. **Test on Hardware** - Always verify on actual Raspberry Pi with USB audio
5. **Document Changes** - Update README and this AGENTS.md file
6. **Follow Code Style** - Match existing patterns and conventions

---

## Resources

- [OpenAI Whisper](https://github.com/openai/whisper)
- [Rhasspy Piper](https://github.com/rhasspy/piper)
- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)
- [ALSA Audio Configuration](https://www.alsa-project.org/)

---

## Agent Metadata

- **Last Updated:** 2025-11-21
- **Total Commits Analyzed:** 1
- **Project Status:** Initial release, fully functional
- **Agent Role:** Documentation and analysis

---

*This document is maintained by AI agents working on the Pluto Chatbot project. It reflects significant changes, architectural decisions, and development patterns to assist future contributors.*
