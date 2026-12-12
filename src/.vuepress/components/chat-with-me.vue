<template>
  <div class="chat-container">
    <div class="chat-messages" ref="messagesContainer">
      <div v-for="(msg, index) in messages" :key="index" :class="['message', msg.role]">
        <div class="message-content">
          <!-- 只有当内容不为空时才渲染 Markdown -->
          <template v-if="msg.content">
            <div v-html="renderMarkdown(msg.content)"></div>
          </template>
          <!-- 当内容为空且正在加载时，显示三个小球的动画 -->
          <template v-else-if="isLoading && index === messages.length - 1">
            <div class="dot-typing">
              <span></span>
              <span></span>
              <span></span>
            </div>
          </template>
        </div>
      </div>

      <!-- 对话末尾的清空聊天记录按钮和灰色虚线 -->
      <div v-if="messages.length > 1 && !isLoading" class="clear-history-divider">
        <div class="divider-line"></div>
        <button class="clear-history-btn" @click="clearMessages">清空聊天记录</button>
        <div class="divider-line"></div>
      </div>
    </div>

    <div class="chat-input-area">
      <textarea ref="inputTextArea" v-model="userInput" @keydown.enter.exact.prevent="sendMessage" @input="onUserInput" placeholder="输入消息，按 Enter 发送，同时按 Shift + Enter 换行..." rows="3"></textarea>
      <button
        class="mic-btn"
        :class="{ live: sttLive, connecting: sttConnecting }"
        type="button"
        :title="sttLive || sttConnecting ? '停止语音输入' : '语音输入'"
        :aria-label="sttLive || sttConnecting ? '停止语音输入' : '语音输入'"
        @click="toggleSpeechToText"
      >
        <svg v-if="sttConnecting" class="mic-spinner" viewBox="0 0 24 24" width="16" height="16">
          <circle cx="12" cy="12" r="8" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-dasharray="36 14" />
        </svg>
        <svg v-else class="mic-icon" viewBox="0 0 24 24" width="16" height="16">
          <path d="M12 3a3 3 0 0 0-3 3v6a3 3 0 0 0 6 0V6a3 3 0 0 0-3-3Z" fill="currentColor" />
          <path d="M7 11a5 5 0 0 0 10 0M12 16v4M9 20h6" stroke="currentColor" stroke-width="2" stroke-linecap="round" fill="none" />
        </svg>
        <span v-if="sttLive" class="mic-wave" aria-hidden="true">
          <i></i><i></i><i></i>
        </span>
      </button>
      <button class="send-btn" @click="isLoading ? stopConversation() : sendMessage()" :disabled="!isLoading && !userInput.trim()">
        <svg v-if="isLoading" viewBox="0 0 24 24" width="16" height="16">
          <rect x="6" y="6" width="12" height="12" rx="1" fill="currentColor" />
        </svg>
        <svg v-else viewBox="0 0 24 24" width="18" height="18">
          <path d="M12 19V5M12 5L5 12M12 5L19 12" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" fill="none" />
        </svg>
      </button>
    </div>
  </div>
</template>

<script>
/**
 * ChatWithMe 组件
 * 提供一个简单的聊天界面，支持流式回复和 Markdown 渲染
 */
export default {
  name: "ChatWithMe",
  data() {
    return {
      messages: [
        {
          role: "assistant",
          content: "你好！我是聊天搭子小白，有什么可以帮你的吗？",
        },
      ],
      userInput: "",
      isLoading: false,
      controller: null,
      md: null, // 存储 markdown-it 实例
      systemPrompt: "你是一个有用的AI助手，你的名字叫小白。你是 JasonBai 的个人博客助手，负责回答读者的各种问题，语气要亲切友好。",
      sttWs: null,
      sttConnected: false,
      sttConnecting: false,
      sttLive: false,
      sttSetupComplete: false,
      sttTalking: false,
      sttManualClosing: false,
      sttFinalText: "",
      sttInterimText: "",
      sttBaseInput: "",
      sttInputContext: null,
      sttMediaStream: null,
      sttSourceNode: null,
      sttProcessorNode: null,
      sttSilentGain: null,
    };
  },
  mounted() {
    // 初始化 markdown-it 实例
    if (typeof window !== "undefined" && window.markdownit) {
      this.md = window.markdownit({
        html: true,
        linkify: true,
        typographer: true,
      });
    }
    // 初始化输入框高度
    this.adjustTextareaHeight();
    if (typeof window !== "undefined") {
      window.addEventListener("beforeunload", this.handlePageUnload);
    }
  },
  beforeDestroy() {
    this.handlePageUnload();
    if (typeof window !== "undefined") {
      window.removeEventListener("beforeunload", this.handlePageUnload);
    }
  },
  methods: {
    onUserInput() {
      if (!this.sttLive && !this.sttConnecting) {
        this.sttBaseInput = this.userInput;
      }
      this.adjustTextareaHeight();
    },
    /**
     * 自动调整输入框高度，最多 4 行
     */
    adjustTextareaHeight() {
      const textarea = this.$refs.inputTextArea;
      if (textarea) {
        // 先重置高度以便重新计算 scrollHeight
        textarea.style.height = "auto";
        // 获取计算出的样式
        const style = window.getComputedStyle(textarea);
        const padding = parseFloat(style.paddingTop) + parseFloat(style.paddingBottom);
        const lineHeight = parseFloat(style.lineHeight) || 21; // 默认 1.5 倍行高
        const maxHeight = padding + lineHeight * 4; // 计算 4 行的最大高度

        // 设置新高度，但不超过 4 行
        if (textarea.scrollHeight > maxHeight) {
          textarea.style.height = `${maxHeight}px`;
          textarea.style.overflowY = "auto";
        } else {
          textarea.style.height = `${textarea.scrollHeight}px`;
          textarea.style.overflowY = "hidden";
        }
      }
    },
    /**
     * 使用 markdown-it 渲染 Markdown 文本
     * @param {string} text - 需要渲染的文本
     */
    renderMarkdown(text) {
      if (!text) return "";
      if (this.md) {
        return this.md.render(text);
      }
      // 如果插件没加载成功，降级处理
      return text.replace(/\n/g, "<br>");
    },

    applySpeechTranscript() {
      const base = this.sttBaseInput;
      const finalText = this.sttFinalText;
      const interimText = this.sttInterimText;
      const joined = finalText + (interimText ? (!/\s$/.test(finalText) && finalText ? " " : "") + interimText : "");
      const spacer = base && joined && !/\s$/.test(base) && !/^\s/.test(joined) ? " " : "";
      this.userInput = base + spacer + joined;
      this.$nextTick(() => this.adjustTextareaHeight());
    },
    arrayBufferToBase64(buffer) {
      const bytes = new Uint8Array(buffer);
      let binary = "";
      const chunkSize = 0x8000;
      for (let i = 0; i < bytes.length; i += chunkSize) {
        binary += String.fromCharCode(...bytes.subarray(i, Math.min(i + chunkSize, bytes.length)));
      }
      return btoa(binary);
    },
    floatTo16BitPCM(float32Array) {
      const buffer = new ArrayBuffer(float32Array.length * 2);
      const view = new DataView(buffer);
      for (let i = 0; i < float32Array.length; i++) {
        const sample = Math.max(-1, Math.min(1, float32Array[i]));
        view.setInt16(i * 2, sample < 0 ? sample * 0x8000 : sample * 0x7fff, true);
      }
      return buffer;
    },
    downsampleTo16k(buffer, inputSampleRate) {
      if (inputSampleRate === 16000) return buffer;
      const ratio = inputSampleRate / 16000;
      const newLength = Math.round(buffer.length / ratio);
      const result = new Float32Array(newLength);
      let offsetBuffer = 0;
      for (let i = 0; i < newLength; i++) {
        const nextOffsetBuffer = Math.round((i + 1) * ratio);
        let accum = 0;
        let count = 0;
        for (let j = offsetBuffer; j < nextOffsetBuffer && j < buffer.length; j++) {
          accum += buffer[j];
          count++;
        }
        result[i] = count ? accum / count : 0;
        offsetBuffer = nextOffsetBuffer;
      }
      return result;
    },
    async websocketDataToText(data) {
      if (typeof data === "string") return data;
      if (data instanceof Blob) return await data.text();
      if (data instanceof ArrayBuffer) return new TextDecoder("utf-8").decode(data);
      if (ArrayBuffer.isView(data)) return new TextDecoder("utf-8").decode(data.buffer);
      return null;
    },
    stopMicrophone(sendAudioStreamEnd) {
      const wasTalking = this.sttTalking;
      this.sttTalking = false;
      if (sendAudioStreamEnd && wasTalking && this.sttWs && this.sttWs.readyState === WebSocket.OPEN) {
        try {
          this.sttWs.send(JSON.stringify({ realtimeInput: { audioStreamEnd: true } }));
        } catch (_) {}
      }
      if (this.sttProcessorNode) {
        try {
          this.sttProcessorNode.disconnect();
        } catch (_) {}
        this.sttProcessorNode.onaudioprocess = null;
        this.sttProcessorNode = null;
      }
      if (this.sttSilentGain) {
        try {
          this.sttSilentGain.disconnect();
        } catch (_) {}
        this.sttSilentGain = null;
      }
      if (this.sttSourceNode) {
        try {
          this.sttSourceNode.disconnect();
        } catch (_) {}
        this.sttSourceNode = null;
      }
      if (this.sttMediaStream) {
        this.sttMediaStream.getTracks().forEach((track) => {
          try {
            track.stop();
          } catch (_) {}
        });
        this.sttMediaStream = null;
      }
      if (this.sttInputContext) {
        try {
          this.sttInputContext.close();
        } catch (_) {}
        this.sttInputContext = null;
      }
    },
    async startMicrophone() {
      this.sttMediaStream = await navigator.mediaDevices.getUserMedia({
        audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true },
      });
      this.sttInputContext = new AudioContext();
      await this.sttInputContext.resume();
      this.sttSourceNode = this.sttInputContext.createMediaStreamSource(this.sttMediaStream);
      this.sttProcessorNode = this.sttInputContext.createScriptProcessor(4096, 1, 1);
      this.sttProcessorNode.onaudioprocess = (event) => {
        if (!this.sttTalking || !this.sttWs || this.sttWs.readyState !== WebSocket.OPEN) return;
        const input = event.inputBuffer.getChannelData(0);
        const downsampled = this.downsampleTo16k(input, this.sttInputContext.sampleRate);
        const pcm16 = this.floatTo16BitPCM(downsampled);
        try {
          this.sttWs.send(
            JSON.stringify({
              realtimeInput: {
                audio: {
                  data: this.arrayBufferToBase64(pcm16),
                  mimeType: "audio/pcm;rate=16000",
                },
              },
            }),
          );
        } catch (error) {
          console.error("[STT] Audio send failed:", error);
        }
      };
      this.sttSourceNode.connect(this.sttProcessorNode);
      this.sttSilentGain = this.sttInputContext.createGain();
      this.sttSilentGain.gain.value = 0;
      this.sttProcessorNode.connect(this.sttSilentGain);
      this.sttSilentGain.connect(this.sttInputContext.destination);
      this.sttTalking = true;
    },
    resetSpeechSession() {
      this.sttConnected = false;
      this.sttConnecting = false;
      this.sttSetupComplete = false;
      this.sttTalking = false;
      this.sttLive = false;
      this.sttWs = null;
      this.sttBaseInput = this.userInput;
    },
    async handleSpeechMessage(event) {
      const text = await this.websocketDataToText(event.data);
      if (!text) return;
      let message;
      try {
        message = JSON.parse(text);
      } catch (error) {
        console.error("[STT] Invalid JSON:", text, error);
        return;
      }
      if (message.setupComplete) {
        this.sttSetupComplete = true;
        this.sttLive = true;
        this.sttConnecting = false;
        try {
          await this.startMicrophone();
        } catch (error) {
          console.error("[STT] Microphone error:", error);
          this.stopMicrophone(false);
          alert("无法访问麦克风，请检查浏览器权限");
          this.stopSpeechSession();
        }
        return;
      }
      if (message.error) {
        console.error("[STT] Gemini error:", message.error);
        alert("转写服务返回错误，请查看控制台");
        return;
      }
      const serverContent = message.serverContent;
      if (!serverContent) return;
      if (serverContent.interimInputTranscription && serverContent.interimInputTranscription.text != null) {
        this.sttInterimText = serverContent.interimInputTranscription.text;
        this.applySpeechTranscript();
      }
      if (serverContent.inputTranscription && serverContent.inputTranscription.text != null) {
        const fragment = serverContent.inputTranscription.text;
        if (fragment) {
          this.sttFinalText += (this.sttFinalText && !/\s$/.test(this.sttFinalText) && !/^\s/.test(fragment) ? " " : "") + fragment;
        }
        this.sttInterimText = "";
        this.applySpeechTranscript();
      }
    },
    connectSpeechToText() {
      if (this.sttConnected || this.sttConnecting) return;
      this.sttConnecting = true;
      this.sttManualClosing = false;
      this.sttFinalText = "";
      this.sttInterimText = "";
      this.sttBaseInput = this.userInput;
      const liveWsUrl = "wss://live.jasonbai.dpdns.org/live";
      try {
        this.sttWs = new WebSocket(liveWsUrl);
      } catch (error) {
        this.sttConnecting = false;
        alert("WebSocket 创建失败");
        return;
      }
      this.sttWs.onopen = () => {
        this.sttConnected = true;
        this.sttSetupComplete = false;
        try {
          this.sttWs.send(
            JSON.stringify({
              setup: {
                model: "models/gemini-transcribe-live-1",
                generationConfig: {
                  responseModalities: ["TEXT"],
                },
                inputAudioTranscription: {
                  languageCodes: [],
                },
              },
            }),
          );
        } catch (error) {
          alert("发送 setup 失败");
        }
      };
      this.sttWs.onmessage = this.handleSpeechMessage;
      this.sttWs.onerror = () => {
        if (!this.sttManualClosing) {
          alert("WebSocket 连接错误");
        }
      };
      this.sttWs.onclose = () => {
        this.stopMicrophone(false);
        this.resetSpeechSession();
        if (!this.sttManualClosing) {
          alert("语音连接已中断，请重新开始");
        }
      };
    },
    stopSpeechSession() {
      this.sttManualClosing = true;
      this.stopMicrophone(true);
      if (this.sttWs && (this.sttWs.readyState === WebSocket.OPEN || this.sttWs.readyState === WebSocket.CONNECTING)) {
        this.sttWs.close(1000, "Transcription ended");
      } else {
        this.resetSpeechSession();
      }
    },
    toggleSpeechToText() {
      if (this.sttConnected || this.sttConnecting || this.sttLive) {
        this.stopSpeechSession();
        return;
      }
      this.connectSpeechToText();
    },
    handlePageUnload() {
      this.sttManualClosing = true;
      this.stopMicrophone(false);
      if (this.sttWs && this.sttWs.readyState === WebSocket.OPEN) {
        try {
          this.sttWs.close(1000, "Page closed");
        } catch (_) {}
      }
    },
    async sendMessage() {
      if (this.isLoading || !this.userInput.trim()) return;
      if (this.sttConnected || this.sttConnecting || this.sttLive) {
        this.stopSpeechSession();
      }

      const prompt = this.userInput.trim();
      // 将用户消息加入对话列表
      this.messages.push({ role: "user", content: prompt });
      this.userInput = "";
      this.isLoading = true;

      // 发送后重置输入框高度
      this.$nextTick(() => {
        this.adjustTextareaHeight();
      });

      // 推送消息后立即滚动到底部
      this.scrollToBottom();

      // 添加一个空的回复消息占位，用于流式显示回复内容
      const assistantMsg = { role: "assistant", content: "" };
      this.messages.push(assistantMsg);

      // 再次滚动以显示加载状态（小球）
      this.scrollToBottom();

      // 如果已有控制器，先取消之前的请求
      if (this.controller) {
        this.controller.abort();
      }
      this.controller = new AbortController();

      // 构造发送给智谱 AI 的对话历史，包含系统提示词，排除掉最后一个空的回复消息
      const history = [
        { role: "system", content: this.systemPrompt },
        ...this.messages.slice(0, -1).map((msg) => ({
          role: msg.role,
          content: msg.content,
        })),
      ];

      // 使用 fetchEventSource 进行流式对话
      try {
        const { fetchEventSource } = await import("../public/lib/fetch-event-source.js");
        await fetchEventSource("https://freeapi.jasonbai.dpdns.org/v1/chat/completions", {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify({
            model: "gemini-3.5-flash-lite",
            messages: history,
            stream: true,
          }),
          signal: this.controller.signal,
          onmessage: (ev) => {
            if (ev.data === "[DONE]") return;
            try {
              const data = JSON.parse(ev.data);
              if (data.choices && data.choices[0] && data.choices[0].delta && data.choices[0].delta.content) {
                assistantMsg.content += data.choices[0].delta.content;
                this.scrollToBottom();
              }
            } catch (e) {
              console.error("解析 JSON 失败", e, ev.data);
            }
          },
          onerror: (err) => {
            if (this.controller?.signal.aborted || err.name === "AbortError") {
              console.log("请求已手动中断");
              return;
            }
            console.error("对话发生错误:", err);
            assistantMsg.content = err.message || "抱歉，发送消息时出现了问题。";
            this.isLoading = false;
            this.controller = null;
            this.scrollToBottom();
            throw err; // 抛出错误以停止自动重连
          },
          onclose: () => {
            this.isLoading = false;
            this.controller = null;
            this.scrollToBottom();
          },
          openWhenHidden: true,
        });
      } catch (err) {
        // 错误已经在 onerror 中处理，或者是因为手动中断导致的
      }
    },

    scrollToBottom() {
      // 使用 requestAnimationFrame 或 $nextTick 确保 DOM 已渲染
      this.$nextTick(() => {
        const container = this.$refs.messagesContainer;
        if (container) {
          // 直接将滚动条设置到最大高度
          container.scrollTop = container.scrollHeight;
        }
      });
    },

    /**
     * 中断当前的 AI 对话
     */
    stopConversation() {
      if (this.controller) {
        this.controller.abort();
        this.controller = null;
      }
      this.isLoading = false;
    },

    /**
     * 清空聊天记录，保留初始欢迎语
     */
    clearMessages() {
      this.messages = [
        {
          role: "assistant",
          content: "你好！我是聊天搭子小白，有什么可以帮你的吗？",
        },
      ];
      // 如果正在加载，停止当前的请求
      if (this.isLoading && this.controller) {
        this.controller.abort();
        this.isLoading = false;
      }
    },
  },
};
</script>

<style scoped>
.chat-container {
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  height: 530px;
  background: #ffffff;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
}

.chat-messages {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 16px;
  /* Firefox 滚动条样式 */
  scrollbar-width: thin;
  scrollbar-color: #cbd5e1 transparent;
}

/* Webkit 滚动条样式 (Chrome, Safari, Edge) */
.chat-messages::-webkit-scrollbar {
  width: 6px;
}

.chat-messages::-webkit-scrollbar-track {
  background: transparent;
}

.chat-messages::-webkit-scrollbar-thumb {
  background-color: #cbd5e1;
  border-radius: 10px;
}

/* 隐藏滚动条两端的箭头按钮 */
.chat-messages::-webkit-scrollbar-button {
  display: none;
}

.message {
  max-width: 80%;
  padding: 10px 16px;
  border-radius: 16px;
  line-height: 1.6;
  font-size: 14.5px;
  position: relative;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.message-content {
  word-break: break-word;
}

/* 适配 Markdown 渲染后的样式 */
.message-content >>> p {
  margin: 0;
}
.message-content >>> p + p {
  margin-top: 10px;
}
.message-content >>> ul,
.message-content >>> ol {
  margin: 10px 0;
  padding-left: 24px;
}
.message-content >>> code {
  background-color: rgba(66, 185, 131, 0.1);
  padding: 2px 6px;
  border-radius: 4px;
  font-family: "Fira Code", monospace;
  color: #2c3e50;
  font-size: 0.9em;
}
.message-content >>> pre {
  background-color: #282c34;
  padding: 16px;
  border-radius: 8px;
  overflow-x: auto;
  margin: 12px 0;
  color: #abb2bf;
}
.message-content >>> pre code {
  background-color: transparent;
  padding: 0;
  color: inherit;
  font-size: 13px;
}
.message-content >>> blockquote {
  border-left: 4px solid #42b983;
  background: rgba(66, 185, 131, 0.05);
  color: #4a5568;
  padding: 8px 16px;
  margin: 12px 0;
  border-radius: 0 4px 4px 0;
}
.message-content >>> img {
  max-width: 100%;
  border-radius: 8px;
  margin: 8px 0;
}
.message-content >>> table {
  border-collapse: collapse;
  width: 100%;
  margin: 12px 0;
  background-color: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 0 0 1px #e2e8f0;
}
.message-content >>> th {
  background-color: #f8fafc;
  font-weight: 600;
  text-align: left;
}
.message-content >>> th,
.message-content >>> td {
  border: 1px solid #e2e8f0;
  padding: 10px 14px;
}

.message.user {
  align-self: flex-end;
  background-color: #42b983;
  color: white;
  border-bottom-right-radius: 4px;
  box-shadow: 0 4px 12px rgba(66, 185, 131, 0.2);
}

/* 用户消息中的代码块背景色调整 */
.message.user .message-content >>> code {
  background-color: rgba(255, 255, 255, 0.2);
  color: white;
}
.message.user .message-content >>> pre {
  background-color: rgba(0, 0, 0, 0.2);
  color: #eee;
}
.message.user .message-content >>> pre code {
  color: inherit;
}

.message.assistant {
  align-self: flex-start;
  background-color: #f1f5f9;
  color: #1e293b;
  border-bottom-left-radius: 4px;
  border: 1px solid #e2e8f0;
}

/* 三个小球的跳动动画 */
.dot-typing {
  display: flex;
  align-items: center;
  gap: 5px;
  height: 24px;
}

.dot-typing span {
  width: 8px;
  height: 8px;
  background-color: #42b983;
  border-radius: 50%;
  animation: dot-typing 1.4s infinite ease-in-out both;
}

.dot-typing span:nth-child(1) {
  animation-delay: -0.32s;
}

.dot-typing span:nth-child(2) {
  animation-delay: -0.16s;
}

@keyframes dot-typing {
  0%,
  80%,
  100% {
    transform: scale(0.6);
    opacity: 0.4;
  }
  40% {
    transform: scale(1);
    opacity: 1;
  }
}

.chat-input-area {
  padding: 16px;
  border-top: 1px solid #e2e8f0;
  display: flex;
  background: white;
  position: relative;
}

textarea {
  flex: 1;
  border: 1px solid #e2e8f0;
  border-radius: 20px;
  padding: 10px 86px 10px 14px;
  resize: none;
  font-family: inherit;
  font-size: 14px;
  line-height: 1.5;
  box-sizing: border-box;
  background: #f8fafc;
  transition: all 0.2s;
}

textarea:focus {
  outline: none;
  border-color: #42b983;
  background: white;
  box-shadow: 0 0 0 3px rgba(66, 185, 131, 0.1);
}

.mic-btn {
  position: absolute;
  right: 70px;
  bottom: 28px;
  width: 34px;
  height: 34px;
  background: #eef4f1;
  color: #42b983;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  padding: 0;
  overflow: hidden;
}

.mic-btn:hover {
  background: #dcefe6;
  transform: scale(1.05);
}

.mic-btn:active {
  transform: scale(0.95);
}

.mic-btn.connecting {
  color: #64748b;
  background: #f1f5f9;
}

.mic-btn.live {
  background: #42b983;
  color: white;
  box-shadow: 0 0 0 0 rgba(66, 185, 131, 0.45);
  animation: mic-pulse 1.6s ease-out infinite;
}

.mic-btn.live .mic-icon {
  opacity: 0.22;
}

.mic-spinner {
  animation: mic-spin 0.8s linear infinite;
}

.mic-wave {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 3px;
}

.mic-wave i {
  display: block;
  width: 3px;
  height: 8px;
  border-radius: 999px;
  background: currentColor;
  animation: mic-bar 0.9s ease-in-out infinite;
}

.mic-wave i:nth-child(1) {
  animation-delay: -0.24s;
  height: 7px;
}

.mic-wave i:nth-child(2) {
  animation-delay: -0.12s;
  height: 14px;
}

.mic-wave i:nth-child(3) {
  height: 9px;
}

@keyframes mic-pulse {
  0% {
    box-shadow: 0 0 0 0 rgba(66, 185, 131, 0.45);
  }
  70% {
    box-shadow: 0 0 0 10px rgba(66, 185, 131, 0);
  }
  100% {
    box-shadow: 0 0 0 0 rgba(66, 185, 131, 0);
  }
}

@keyframes mic-spin {
  to {
    transform: rotate(360deg);
  }
}

@keyframes mic-bar {
  0%,
  100% {
    transform: scaleY(0.45);
    opacity: 0.7;
  }
  50% {
    transform: scaleY(1);
    opacity: 1;
  }
}

.send-btn {
  position: absolute;
  right: 28px;
  bottom: 28px;
  width: 34px;
  height: 34px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  padding: 0;
}

.send-btn:disabled {
  background: #a6e7ca;
  cursor: not-allowed;
}

.send-btn:not(:disabled):hover {
  background: #33a06f;
  transform: scale(1.05);
}

.send-btn:not(:disabled):active {
  transform: scale(0.95);
}

.clear-history-divider {
  display: flex;
  align-items: center;
  margin: 16px 0;
  gap: 7px;
}

.divider-line {
  flex: 1;
  border-top: 1px solid #e2e8f0;
}

.clear-history-btn {
  background: #f8fafc;
  border: 1px solid transparent;
  color: #64748b;
  font-size: 12px;
  padding: 5px 16px;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.2s;
  font-weight: 500;
  height: auto;
}

.chat-container .clear-history-btn:hover {
  color: #42b983;
  border-color: #42b983;
  background-color: rgba(66, 185, 131, 0.05);
}
</style>
