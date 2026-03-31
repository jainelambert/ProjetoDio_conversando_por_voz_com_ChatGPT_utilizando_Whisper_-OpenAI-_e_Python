# 🎙️ Assistente de Voz com Python, Whisper e ChatGPT

Este projeto demonstra como criar um fluxo completo de interação por voz usando **Python**, **JavaScript**, **Whisper (OpenAI)**, **ChatGPT** e **gTTS**.  
O usuário fala, o áudio é gravado, transcrito, processado pelo ChatGPT e a resposta é sintetizada em voz.

---

## 🚀 Funcionalidades

1. **Gravação de Áudio com Python + JavaScript**
   - Utiliza a API `MediaStream Recording` via JavaScript.
   - O áudio é capturado no Google Colab e salvo como `.wav`.

2. **Reconhecimento de Fala com Whisper (OpenAI)**
   - Transcreve o áudio gravado para texto.
   - Suporte a múltiplos idiomas.

3. **Integração com a API do ChatGPT**
   - Envia a transcrição para o modelo GPT-4.
   - Recebe uma resposta textual inteligente.

4. **Síntese de Voz com gTTS**
   - Converte a resposta do ChatGPT em áudio.
   - Reproduz a resposta diretamente no Colab.

---

