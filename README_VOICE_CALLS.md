# Hermes Agent with Voice Call Support

This fork of Hermes Agent adds full voice call functionality, allowing you to have spoken conversations with the AI agent.

## Voice Call Features

### What is Voice Call?

Voice call mode allows you to talk to Hermes via your microphone and hear responses through your speakers. It supports:

- **Full-duplex conversation**: Talk and listen simultaneously
- **Multiple voice engines**: GPT-Live, Grok-Live, Gemini-Live, ElevenLabs
- **Natural voice interaction**: No typing required
- **Smart delegation**: The voice system delegates complex tasks to Hermes' full agent capabilities

### How It Works

The voice system uses a client-delegation architecture:

1. **Voice Renderer** (Frontend): Handles WebRTC media (microphone input, speaker output)
2. **Voice Engine** (Backend): Processes speech-to-text and text-to-speech
3. **Hermes Agent**: Performs actual tasks using full toolset

When you speak, the system:
1. Converts your speech to text (STT)
2. Sends the text to Hermes for processing
3. Converts Hermes' response back to speech (TTS)
4. Streams audio in real-time

## Supported Voice Engines

### 1. GPT-Live (Recommended)
- **Provider**: OpenAI / Nous Research
- **Cost**: $0.05/minute (OpenAI) or uses Nous credits
- **Voices**: marin, cedar, quartz, ripple, vesper, willow, stone, gleam, meridian
- **Setup**: Requires OpenAI API key or Nous account with paid access

### 2. Grok-Live
- **Provider**: xAI
- **Setup**: Requires xAI API key

### 3. Gemini-Live
- **Provider**: Google Gemini
- **Setup**: Requires Google Cloud API key

### 4. ElevenLabs Live
- **Provider**: ElevenLabs
- **Cost**: Uses your ElevenLabs subscription
- **Note**: Opt-in only, not included in auto selection

## Configuration

### Voice Chat Mode

Add to your `config.yaml`:

```yaml
voice:
  voice_chat_mode: auto  # Options: auto, chained, gpt-live, grok-live, gemini-live
```

Modes:
- `auto`: Automatically selects the first available engine
- `chained`: Traditional STT → turn → TTS (no live voice)
- `gpt-live`: Use GPT-Live for full-duplex voice
- `grok-live`: Use Grok-Live
- `gemini-live`: Use Gemini Live

### Voice Settings

```yaml
voice:
  voice_chat_mode: gpt-live
  gpt_live:
    voice: cedar  # Default voice
    model: gpt-live-1.1  # Default model
    auth: auto  # How to authenticate
```

## Setup Instructions

### Prerequisites

1. **Python 3.11+** and required dependencies (already installed with Hermes)
2. **Audio hardware**: Microphone and speakers
3. **Voice API credentials** (one of):
   - OpenAI API key
   - Nous Research account
   - xAI API key (for Grok)
   - Google Cloud API key (for Gemini)
   - ElevenLabs API key

### Installation

1. Clone this repository:
```bash
git clone https://github.com/zaid-akroush/zaid-akroush-hermes-agent.git
cd zaid-akroush-hermes-agent
```

2. Set up your voice credentials in `config.yaml`:

```yaml
voice:
  voice_chat_mode: gpt-live
  gpt_live:
    voice: cedar
    auth: auto
```

3. Add your API key to environment variables:

```bash
export OPENAI_API_KEY="your-key-here"
```

Or add to `.env`:
```
OPENAI_API_KEY=your-key-here
```

### Starting Hermes

```bash
python run_agent.py
```

## Usage

### Starting a Voice Call

1. **Via CLI**:
```bash
hermes voice-call
```

2. **Via Desktop App**:
- Open the Hermes desktop application
- Click the microphone icon
- Start speaking!

### Voice Commands

While in voice call mode, you can:
- **Ask questions**: "What's the weather?"
- **Run commands**: "Check my git status"
- **Search the web**: "Find information about AI security"
- **Execute tasks**: "Create a new project folder"

### Ending a Call

- Press the hang-up button in the UI
- Say "hang up" or "end call" (if configured)
- Close the application

## Technical Architecture

### Frontend (Desktop App)

Located in `apps/desktop/src/lib/`:

- **voice-live.ts**: Main voice call manager
- **voice-playback.ts**: Audio playback handling
- **voice-client-direct.ts**: Direct client communication
- **voice-live-engines.ts**: Engine selection and management

### Backend (Python)

Located in `speech/`:

- **speech/voice/live.py**: GPT-Live integration
- **speech/voice/live_engines.py**: Engine definitions
- **speech/voice/live_policy.py**: Voice policies and personas
- **speech/transcription/**: Speech-to-text processing
- **speech/synthesis/**: Text-to-speech generation

### Data Flow

```
User Voice → WebRTC → STT → Hermes Agent → TTS → WebRTC → User Ears
```

### Key Components

1. **Live Session**: WebRTC connection for real-time audio
2. **Delegation**: Voice engine delegates tasks to Hermes
3. **Streaming**: Bidirectional audio streaming
4. **Floor Control**: Manages who speaks when

## Troubleshooting

### Common Issues

**No audio output**:
- Check system volume
- Verify speakers are working
- Check WebRTC permissions

**Microphone not detected**:
- Grant microphone permissions in browser/desktop app
- Check system audio settings
- Test with another app

**Voice engine unavailable**:
- Verify API keys are correct
- Check internet connection
- Ensure credentials are in config.yaml

**Poor audio quality**:
- Use a good quality microphone
- Reduce background noise
- Adjust audio levels in system settings

### Debug Mode

Enable verbose logging:
```yaml
logging:
  level: DEBUG
  voice: DEBUG
```

## Security Considerations

- **API Keys**: Never commit API keys to version control
- **Microphone Access**: Only grant when needed
- **Data Privacy**: Voice data is processed through your chosen provider
- **Local Processing**: Some transcription can be done locally (Whisper)

## Performance

- **Latency**: ~200-500ms typical (depends on provider)
- **CPU Usage**: Moderate (audio processing + agent)
- **Memory**: ~500MB-1GB (includes Hermes agent)
- **Network**: Requires stable connection for real-time audio

## Contributing

This is a fork for voice call experimentation. For the main Hermes Agent project, see:
https://github.com/NousResearch/hermes-agent

## License

Same as original Hermes Agent repository.

## Credits

- Original Hermes Agent: Nous Research
- Voice call implementation: Based on GPT-Live, Grok-Live, and Hermes voice system
- Documentation: Created for this fork

## Support

For issues specific to this fork, open an issue on GitHub.
For general Hermes Agent questions, see the main repository.
