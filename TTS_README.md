# CallWaiting AI TTS Service

This repository contains the Text-to-Speech (TTS) implementation for CallWaiting AI, featuring OdiaDev TTS integration and custom TTS services.

## 🎯 Features

- **OdiaDev TTS Integration**: High-quality voice synthesis using OdiaDev TTS API
- **Custom TTS Service**: Flexible TTS service architecture
- **Voice Configuration**: Multiple voice options and customization
- **Debug Tools**: Comprehensive testing and debugging utilities

## 📁 File Structure

```
├── lib/
│   ├── odiadev-tts.ts          # Main OdiaDev TTS implementation
│   ├── custom-tts.ts           # Custom TTS service wrapper
│   └── services/tts/
│       └── odiadev.ts          # OdiaDev TTS service implementation
├── scripts/
│   ├── debug-tts.js            # TTS debugging utility
│   ├── test-tts-voice-generation.js  # Voice generation testing
│   └── fix-agent-tts-config.js # Agent TTS configuration fixer
└── tts-package.json           # TTS-specific package configuration
```

## 🚀 Quick Start

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Set Environment Variables**:
   ```bash
   export ODIADEV_TTS_API_KEY="your_api_key_here"
   export ODIADEV_TTS_BASE_URL="https://minimax-tts-odiadev.onrender.com"
   ```

3. **Test TTS Functionality**:
   ```bash
   npm run test
   ```

4. **Debug TTS Issues**:
   ```bash
   npm run debug
   ```

## 🔧 Configuration

### Environment Variables

- `ODIADEV_TTS_API_KEY`: Your OdiaDev TTS API key
- `ODIADEV_TTS_BASE_URL`: OdiaDev TTS service base URL (default: https://minimax-tts-odiadev.onrender.com)

### Voice Configuration

The TTS service supports multiple voice options:

```typescript
interface VoiceConfig {
  id: string;
  name: string;
  gender: 'male' | 'female';
  language: string;
  speed?: number;
  pitch?: number;
}
```

## 📝 Usage Examples

### Basic TTS Usage

```typescript
import { OdiaDevTTS } from './lib/odiadev-tts';

const tts = new OdiaDevTTS({
  apiKey: process.env.ODIADEV_TTS_API_KEY,
  baseUrl: process.env.ODIADEV_TTS_BASE_URL
});

// Synthesize speech
const result = await tts.synthesize({
  text: "Hello, welcome to CallWaiting AI!",
  voice: "marcus",
  format: "mp3"
});

console.log('Audio URL:', result.audioUrl);
```

### Custom TTS Service

```typescript
import { CustomTTS } from './lib/custom-tts';

const tts = new CustomTTS({
  provider: 'odiadev',
  config: {
    apiKey: process.env.ODIADEV_TTS_API_KEY,
    baseUrl: process.env.ODIADEV_TTS_BASE_URL
  }
});

// Get available voices
const voices = await tts.getVoices();
console.log('Available voices:', voices);
```

## 🛠️ Debugging

### Debug Script

The debug script helps identify TTS issues:

```bash
npm run debug
```

This will:
- Test API connectivity
- List available voices
- Test voice synthesis
- Check configuration

### Common Issues

1. **API Key Issues**: Ensure your OdiaDev TTS API key is valid
2. **Network Connectivity**: Check if the TTS service URL is accessible
3. **Voice Configuration**: Verify voice IDs are correct

## 🔒 Security

- API keys are stored in environment variables
- TTS requests are logged for debugging
- Rate limiting is implemented to prevent abuse

## 📊 Performance

- **Response Time**: Typically < 2 seconds for voice synthesis
- **Audio Quality**: High-quality MP3 output
- **Rate Limiting**: Built-in protection against abuse

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details.

## 🆘 Support

For issues and support:
- Check the debug script output
- Review the logs for error messages
- Ensure all environment variables are set correctly

---

**CallWaiting AI TTS Service** - Powered by OdiaDev TTS
