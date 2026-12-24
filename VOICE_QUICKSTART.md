# Voice Call Quick Start Guide

## What You Get

This fork adds **full voice calling** to Hermes Agent. Talk to Hermes naturally - no typing required.

## Quick Setup (5 minutes)

### 1. Get an OpenAI API Key

Visit: https://platform.openai.com/api-keys

- Create a new API key
- Copy it (you'll need it)
- **Cost**: $0.05/minute of voice time

### 2. Configure Your Environment

Add this to your shell:

```bash
export OPENAI_API_KEY="sk-..."
```

Or create `.env` in your repo root:

```
OPENAI_API_KEY=sk-...
```

### 3. Set Voice Mode

Edit `config.yaml` (or `.hermes/config.yaml`):

```yaml
voice:
  voice_chat_mode: gpt-live
  gpt_live:
    voice: cedar
    auth: auto
```

**Voice options**: marin, cedar, quartz, ripple, vesper, willow, stone, gleam, meridian

### 4. Start Hermes

```bash
python run_agent.py
```

### 5. Start a Voice Call

**Option A - Desktop App**:
- Open the Hermes desktop app
- Click the microphone icon 🎤
- Start talking!

**Option B - CLI**:
```bash
hermes voice-call
```

That's it! You're now having a voice conversation with Hermes.

## What You Can Do

- **Ask questions**: "What's the weather in Debrecen?"
- **Search web**: "Find recent AI security papers"
- **Run commands**: "Check my git status"
- **Execute tasks**: "Create a new Python project"
- **Code help**: "Write a function to parse JSON"

## Hanging Up

- Press the hang-up button in the UI
- Say "hang up" (if enabled)
- Close the app

## Troubleshooting

### No Voice Output

```bash
# Check voice status
hermes voice-status

# Verify API key
echo $OPENAI_API_KEY
```

### Microphone Not Working

- Check browser/desktop permissions
- Test with another app (Discord, Zoom)
- Check system volume settings

### Voice Engine Unavailable

```bash
# List available engines
hermes voice-list-engines
```

Common issues:
- API key is invalid → regenerate at OpenAI
- No internet → check connection
- Wrong config path → verify `config.yaml` location

## Advanced Configuration

### Custom Voice

```yaml
voice:
  voice_chat_mode: gpt-live
  gpt_live:
    voice: ripple  # Your preferred voice
    model: gpt-live-1.1
```

### Use ElevenLabs (Premium)

```yaml
voice:
  voice_chat_mode: elevenlabs-live
  elevenlabs:
    api_key: "..."
    voice: "Bella"
```

### Use Grok (xAI)

```yaml
voice:
  voice_chat_mode: grok-live
  grok_live:
    api_key: "..."
```

## Performance Tips

1. **Use good microphone**: External USB mics work best
2. **Quiet room**: Reduces background noise
3. **Stable internet**: 5+ Mbps recommended
4. **Close other apps**: Free up CPU/RAM

## Voice Engines Comparison

| Engine | Cost | Quality | Setup |
|--------|------|---------|-------|
| GPT-Live | $0.05/min | ⭐⭐⭐⭐⭐ | OpenAI key |
| Grok-Live | $0.02/min | ⭐⭐⭐⭐☆ | xAI key |
| Gemini-Live | Free tier | ⭐⭐⭐⭐ | Google key |
| ElevenLabs | Subscription | ⭐⭐⭐⭐⭐ | ElevenLabs key |

## Next Steps

1. **Experiment**: Try different voices
2. **Share**: Create a PR with your improvements
3. **Contribute**: Add new voice engines or features

## Support

- **Issues**: Create GitHub issue
- **Docs**: See `README_VOICE_CALLS.md`
- **Original**: https://github.com/NousResearch/hermes-agent

---

**Ready to talk? Start Hermes and click the microphone!** 🎤
