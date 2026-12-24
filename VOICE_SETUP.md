# Voice Call Setup Guide

## Prerequisites

Before setting up voice calling, ensure you have:

- ✅ **Python 3.11+** (already installed with Hermes)
- ✅ **Audio hardware**: Microphone + speakers
- ✅ **Stable internet**: 5+ Mbps
- ✅ **One voice API key** (choose below)

## Choose Your Voice Provider

### Option 1: OpenAI (Recommended) ⭐

**Best for**: Quality, ease of use, wide voice selection

**Cost**: $0.05/minute

**Setup**:
1. Visit: https://platform.openai.com/api-keys
2. Create API key
3. Copy to `OPENAI_API_KEY` environment variable

**Voices available**: marin, cedar, quartz, ripple, vesper, willow, stone, gleam, meridian

**Models**: gpt-live-1.2, gpt-live-1.1, gpt-live-1

---

### Option 2: xAI (Grok)

**Best for**: Low cost, fast responses

**Cost**: ~$0.02/minute

**Setup**:
1. Visit: https://x.ai/research
2. Apply for API access
3. Get Grok API key

**Voices**: sol, arbor, breeze, cove, ember, juniper, maple, spruce, vale

---

### Option 3: Google Gemini

**Best for**: Free tier, good quality

**Cost**: Free tier available, then pay-as-you-go

**Setup**:
1. Visit: https://makersuite.google.com
2. Create project
3. Get Gemini API key

**Voices**: Multiple Google voices available

---

### Option 4: ElevenLabs

**Best for**: Premium voice quality

**Cost**: Subscription required

**Setup**:
1. Visit: https://elevenlabs.io
2. Create account
3. Get API key

**Voices**: 30+ premium voices

---

## Configuration Files

### 1. Environment Variables

Create `.env` in your repo root:

```bash
# OpenAI
OPENAI_API_KEY=sk-proj-...

# xAI (optional)
GROK_API_KEY=...

# Google (optional)
GEMINI_API_KEY=...

# ElevenLabs (optional)
ELEVENLABS_API_KEY=...
```

Or use shell variables:

```bash
# Bash/Zsh
export OPENAI_API_KEY="sk-proj-..."

# PowerShell
$env:OPENAI_API_KEY="sk-proj-..."
```

### 2. Config File

Edit `config.yaml` (or `.hermes/config.yaml`):

```yaml
# Voice chat mode
voice:
  voice_chat_mode: gpt-live  # Options: auto, chained, gpt-live, grok-live, gemini-live, elevenlabs-live
  
  # GPT-Live settings
  gpt_live:
    voice: cedar              # Your preferred voice
    model: gpt-live-1.1      # Your preferred model
    auth: auto               # How to authenticate
    
  # ElevenLabs settings (if using)
  elevenlabs:
    voice: Bella             # ElevenLabs voice
    model: eleven_multilingual_v2
    
  # Grok settings (if using)
  grok_live:
    voice: sol               # Grok voice
    model: gpt-live-1.1-codex
    
  # Gemini settings (if using)
  gemini_live:
    voice: default
    model: gemini-2.0-flash-exp

# Optional: Greeting text
voice_greeting: true  # Say greeting when call starts
```

### 3. Desktop App Settings

Open the Hermes desktop app:
1. Go to Settings → Voice
2. Select your preferred voice engine
3. Choose your voice
4. Test microphone
5. Save

## Testing Your Setup

### 1. Verify API Key

```bash
# Test OpenAI key
curl https://api.openai.com/v1/models -H "Authorization: Bearer $OPENAI_API_KEY"
```

### 2. Check Voice Status

```bash
hermes voice-status
```

Expected output:
```
Voice mode: gpt-live
Status: available
Model: gpt-live-1.1
Voice: cedar
```

### 3. Test Microphone

```bash
hermes voice-test-mic
```

Should play back your voice.

### 4. Start Test Call

```bash
hermes voice-call --test
```

Say "Hello" - you should hear a response.

## Common Issues

### "API key invalid"

**Solution**: 
```bash
# Regenerate key at provider
# OpenAI: https://platform.openai.com/api-keys
# xAI: https://x.ai/research
```

### "No audio output"

**Solution**:
1. Check system volume
2. Verify speakers are working
3. Check WebRTC permissions
4. Restart app

### "Microphone not detected"

**Solution**:
1. Grant microphone permissions
2. Check system audio settings
3. Test with another app
4. Restart app

### "Engine unavailable"

**Solution**:
```bash
# Check which engines are available
hermes voice-list-engines

# Set fallback to chained mode
voice.voice_chat_mode: chained
```

### "Poor audio quality"

**Solution**:
1. Use external microphone
2. Reduce background noise
3. Close other audio apps
4. Adjust system audio levels

## Advanced Setup

### Custom Voice Profile

Create `.hermes/voice-profile.yaml`:

```yaml
profile:
  name: "Professional"
  voice: cedar
  pitch: 1.0
  volume: 1.0
  enable_greeting: true
  enable_transcript: false

profile:
  name: "Casual"
  voice: willow
  pitch: 0.9
  volume: 1.0
  enable_greeting: true
  enable_transcript: true
```

### Multi-Language Support

```yaml
voice:
  gpt_live:
    voice: cedar
    language: en-US

# Switch languages dynamically
hermes voice-set-language "es-ES"
```

### Local Transcription (Privacy)

Use Whisper locally instead of cloud:

```yaml
voice:
  transcription:
    method: local
    whisper_model: base  # Options: tiny, base, small, medium, large
```

## Voice Commands

While in voice call mode:

| Command | Action |
|---------|--------|
| "hang up" | End call |
| "repeat that" | Re-speak last response |
| "transcript" | Show text transcript |
| "help" | Show available commands |
| "status" | Show call status |

## Monitoring Usage

```bash
# Check voice usage
hermes voice-usage

# View API costs
hermes voice-costs
```

## Security Notes

- ⚠️ Never commit API keys to git
- ⚠️ Use `.gitignore` to exclude `.env`
- ⚠️ Only grant microphone when needed
- ⚠️ Voice data goes through your API provider

## Troubleshooting Checklist

- [ ] API key is valid
- [ ] Internet connection stable
- [ ] Microphone permissions granted
- [ ] Speakers working
- [ ] Config file correct
- [ ] Voice engine selected
- [ ] No conflicting apps running

## Getting Help

1. **Check docs**: `README_VOICE_CALLS.md`
2. **Quick start**: `VOICE_QUICKSTART.md`
3. **GitHub issues**: Create issue on repo
4. **Original Hermes**: https://github.com/NousResearch/hermes-agent

---

## Next Steps After Setup

1. ✅ Test voice call with simple question
2. ✅ Try different voices
3. ✅ Experiment with commands
4. ✅ Share feedback/improvements

**Happy talking!** 🎤
