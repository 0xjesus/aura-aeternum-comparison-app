<template>
  <div class="ai-arena-wrapper">
    <div class="grid-background"></div>
    <div class="arena-container">
      <header class="arena-header">
        <div class="header-content">
          <div class="logo-mark">
            <div class="logo-pulse"></div>
            <svg class="logo-icon" viewBox="0 0 24 24" fill="none">
              <path d="M13 10V3L4 14h7v7l9-11h-7z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </div>
          <div class="header-text">
            <h1 class="header-title">AURA ETERNUM</h1>
            <p class="header-subtitle">CHAIN OF THOUGHT COMPARISON</p>
          </div>
        </div>
        <div v-if="status" class="status-indicator">
          <span class="status-dot"></span>
          <span class="status-text">{{ status }}</span>
        </div>
      </header>
      <section class="control-surface">
        <div class="scenario-section">
          <h2 class="section-label">SELECT SCENARIO</h2>
          <div class="scenario-grid">
            <button
              v-for="(prompt, key) in prompts"
              :key="key"
              @click="selectScenario(key)"
              :class="['scenario-card', { 'active': selectedPrompt === key && !useCustom }]"
            >
              <span class="scenario-icon">{{ key.split(' ')[0] }}</span>
              <span class="scenario-label">{{ key.slice(2) }}</span>
              <div class="scenario-hover-line"></div>
            </button>
          </div>
        </div>
        <div v-if="!useCustom && selectedPrompt" class="prompt-display">
          <div class="prompt-header">
            <span class="prompt-label">CURRENT PROMPT</span>
            <span class="prompt-scenario">{{ selectedPrompt }}</span>
          </div>
          <div class="prompt-content">
            {{ prompts[selectedPrompt] }}
          </div>
        </div>
        <div class="custom-section">
          <button @click="toggleCustom" class="custom-toggle">
            <span class="toggle-label">CUSTOM MODE</span>
            <div class="toggle-switch">
              <div :class="['toggle-handle', { 'active': useCustom }]"></div>
            </div>
          </button>
          <transition name="expand">
            <div v-if="useCustom" class="custom-input-wrapper">
              <textarea
                v-model="customPrompt"
                placeholder="ENTER YOUR PROMPT..."
                class="custom-input"
                rows="3"
              ></textarea>
            </div>
          </transition>
        </div>
        
        <div class="custom-section">
          <h2 class="section-label">SYSTEM PROMPT</h2>
          <button @click="useSystemPrompt = !useSystemPrompt" class="custom-toggle">
            <span class="toggle-label">USE SYSTEM PROMPT</span>
            <div class="toggle-switch">
              <div :class="['toggle-handle', { 'active': useSystemPrompt }]"></div>
            </div>
          </button>
          <transition name="expand">
            <div v-if="useSystemPrompt" class="custom-input-wrapper">
              <textarea
                v-model="systemPrompt"
                placeholder="ENTER SYSTEM PROMPT..."
                class="custom-input"
                rows="3"
              ></textarea>
            </div>
          </transition>
        </div>
        <div class="parameters-section">
          <div class="parameter">
            <div class="parameter-header">
              <span class="parameter-label">TEMPERATURE</span>
              <span class="parameter-value">{{ temperature }}</span>
            </div>
            <div class="slider-container">
              <input
                type="range"
                v-model="temperature"
                min="0.1"
                max="1"
                step="0.1"
                class="parameter-slider"
              >
              <div class="slider-track"></div>
              <div class="slider-fill" :style="`width: ${temperature * 100}%`"></div>
            </div>
          </div>
          <div class="parameter">
            <div class="parameter-header">
              <span class="parameter-label">MAX TOKENS</span>
              <span class="parameter-value">{{ maxTokens }}</span>
            </div>
            <div class="slider-container">
<input
  type="range"
  v-model="maxTokens"
  min="2000"
  max="30000"
  step="1000"
  class="parameter-slider"
>
              <div class="slider-track"></div>
              <div class="slider-fill" :style="`width: ${((maxTokens - 2000) / 28000) * 100}%`"></div>
            </div>
          </div>
          <div v-if="OPENAI_API_KEY" class="parameter">
            <div class="parameter-header">
              <span class="parameter-label">VOICE</span>
              <span class="parameter-value">{{ selectedVoice }}</span>
            </div>
            <select v-model="selectedVoice" class="voice-select">
              <option v-for="(name, key) in VOICES" :key="key" :value="name">
                {{ key }}
              </option>
            </select>
          </div>
        </div>
        <button
          @click="generateComparison"
          :disabled="loading"
          class="generate-button"
        >
          <div class="button-background"></div>
          <span v-if="!loading" class="button-content">
            <svg class="button-icon" viewBox="0 0 24 24" fill="none">
              <path d="M13 10V3L4 14h7v7l9-11h-7z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
            GENERATE
          </span>
          <span v-else class="button-content">
            <div class="spinner">
              <div class="spinner-blade"></div>
              <div class="spinner-blade"></div>
              <div class="spinner-blade"></div>
            </div>
            PROCESSING
          </span>
        </button>
      </section>
      <section v-if="baseResponse || auraResponse" class="results-section">
        <div class="results-header">
          <h2 class="results-title">COMPARISON RESULTS</h2>
          <div class="results-meta">
            <span v-if="baseResponseTime">BASE: {{ baseResponseTime }}MS</span>
            <span v-if="auraResponseTime">AURA: {{ auraResponseTime }}MS</span>
            <span v-if="OPENAI_API_KEY">VOICE: {{ selectedVoice }}</span>
          </div>
        </div>
        <div class="models-container">
          <div class="model-column">
            <div class="model-header">
              <div class="model-indicator base"></div>
              <h3 class="model-name">BASE MODEL</h3>
            </div>
            <div v-if="baseReasoning" class="reasoning-section">
              <button @click="baseExpanded = !baseExpanded" class="reasoning-toggle">
                <span>CHAIN OF THOUGHT</span>
                <svg class="toggle-arrow" :class="{ 'expanded': baseExpanded }" viewBox="0 0 24 24" fill="none">
                  <path d="M6 9l6 6 6-6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </button>
              <transition name="collapse">
                <div v-if="baseExpanded" class="reasoning-content">
                  <div
                    v-for="(step, index) in parseReasoning(baseReasoning)"
                    :key="index"
                    class="thought-step"
                    :style="`animation-delay: ${index * 0.1}s`"
                  >
                    <span class="step-number">{{ String(index + 1).padStart(2, '0') }}</span>
                    <span class="step-text">{{ step }}</span>
                  </div>
                </div>
              </transition>
            </div>
            <div class="response-section">
              <div class="response-header">
                <span class="response-label">RESPONSE</span>
                <div class="response-actions">
                  <button @click="copyResponse('base')" class="action-button" title="COPY"><svg viewBox="0 0 24 24" fill="none"><path d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" stroke="currentColor" stroke-width="1.5"/></svg></button>
                  <button @click="downloadText('base')" class="action-button" title="DOWNLOAD TEXT"><svg viewBox="0 0 24 24" fill="none"><path d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M9 19l3 3m0 0l3-3m-3 3V10" stroke="currentColor" stroke-width="1.5"/></svg></button>
                  <button @click="generateAudio('base')" :disabled="baseAudioLoading || !baseResponse || !OPENAI_API_KEY" class="action-button" title="GENERATE VOICE">
                    <svg v-if="!baseAudioLoading" viewBox="0 0 24 24" fill="none"><path d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z" stroke="currentColor" stroke-width="1.5"/></svg>
                    <div v-else class="mini-spinner"></div>
                  </button>
                  <button v-if="baseAudioUrl" @click="togglePlayAudio('base')" class="action-button" title="PLAY/PAUSE">
                    <svg v-if="!baseAudioPlaying" viewBox="0 0 24 24" fill="none"><path d="M5 3l14 9-14 9V3z" stroke="currentColor" stroke-width="1.5"/></svg>
                    <svg v-else viewBox="0 0 24 24" fill="none"><path d="M6 4h4v16H6V4zm8 0h4v16h-4V4z" stroke="currentColor" stroke-width="1.5"/></svg>
                  </button>
                  <button v-if="baseAudioUrl" @click="downloadAudio('base')" class="action-button" title="DOWNLOAD AUDIO"><svg viewBox="0 0 24 24" fill="none"><path d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" stroke="currentColor" stroke-width="1.5"/></svg></button>
                  <button @click="showBaseRaw = !showBaseRaw" class="action-button" title="SHOW RAW RESPONSE"><svg viewBox="0 0 24 24" fill="none"><path d="M16 18l6-6-6-6M8 6l-6 6 6 6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
                </div>
              </div>
              <div v-if="showBaseRaw" class="raw-response-viewer">
                <pre>{{ baseRawResponse }}</pre>
              </div>
              <div class="response-content-large">
                <audio ref="baseAudioElement" v-if="baseAudioUrl" :src="baseAudioUrl" @ended="baseAudioPlaying = false" style="display: none;"></audio>
                <div v-if="baseResponse" class="markdown-content" v-html="renderMarkdown(baseResponse)"></div>
                <div v-else class="awaiting">AWAITING RESPONSE...</div>
              </div>
            </div>
          </div>
          <div class="models-divider">
            <div class="divider-line"></div>
            <span class="divider-text">VS</span>
            <div class="divider-line"></div>
          </div>
          <div class="model-column">
            <div class="model-header">
              <div class="model-indicator aura"></div>
              <h3 class="model-name">AURA MODEL</h3>
            </div>
            <div v-if="auraReasoning" class="reasoning-section">
              <button @click="auraExpanded = !auraExpanded" class="reasoning-toggle">
                <span>CHAIN OF THOUGHT</span>
                <svg class="toggle-arrow" :class="{ 'expanded': auraExpanded }" viewBox="0 0 24 24" fill="none"><path d="M6 9l6 6 6-6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
              </button>
              <transition name="collapse">
                <div v-if="auraExpanded" class="reasoning-content">
                  <div v-for="(step, index) in parseReasoning(auraReasoning)" :key="index" class="thought-step" :style="`animation-delay: ${index * 0.1}s`">
                    <span class="step-number">{{ String(index + 1).padStart(2, '0') }}</span>
                    <span class="step-text">{{ step }}</span>
                  </div>
                </div>
              </transition>
            </div>
            <div class="response-section">
              <div class="response-header">
                <span class="response-label">RESPONSE</span>
                <div class="response-actions">
                  <button @click="copyResponse('aura')" class="action-button" title="COPY"><svg viewBox="0 0 24 24" fill="none"><path d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" stroke="currentColor" stroke-width="1.5"/></svg></button>
                  <button @click="downloadText('aura')" class="action-button" title="DOWNLOAD TEXT"><svg viewBox="0 0 24 24" fill="none"><path d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M9 19l3 3m0 0l3-3m-3 3V10" stroke="currentColor" stroke-width="1.5"/></svg></button>
                  <button @click="generateAudio('aura')" :disabled="auraAudioLoading || !auraResponse || !OPENAI_API_KEY" class="action-button" title="GENERATE VOICE">
                    <svg v-if="!auraAudioLoading" viewBox="0 0 24 24" fill="none"><path d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z" stroke="currentColor" stroke-width="1.5"/></svg>
                    <div v-else class="mini-spinner"></div>
                  </button>
                  <button v-if="auraAudioUrl" @click="togglePlayAudio('aura')" class="action-button" title="PLAY/PAUSE">
                    <svg v-if="!auraAudioPlaying" viewBox="0 0 24 24" fill="none"><path d="M5 3l14 9-14 9V3z" stroke="currentColor" stroke-width="1.5"/></svg>
                    <svg v-else viewBox="0 0 24 24" fill="none"><path d="M6 4h4v16H6V4zm8 0h4v16h-4V4z" stroke="currentColor" stroke-width="1.5"/></svg>
                  </button>
                  <button v-if="auraAudioUrl" @click="downloadAudio('aura')" class="action-button" title="DOWNLOAD AUDIO"><svg viewBox="0 0 24 24" fill="none"><path d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" stroke="currentColor" stroke-width="1.5"/></svg></button>
                  <button @click="showAuraRaw = !showAuraRaw" class="action-button" title="SHOW RAW RESPONSE"><svg viewBox="0 0 24 24" fill="none"><path d="M16 18l6-6-6-6M8 6l-6 6 6 6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
                </div>
              </div>
              <div v-if="showAuraRaw" class="raw-response-viewer">
                <pre>{{ auraRawResponse }}</pre>
              </div>
              <div class="response-content-large">
                <audio ref="auraAudioElement" v-if="auraAudioUrl" :src="auraAudioUrl" @ended="auraAudioPlaying = false" style="display: none;"></audio>
                <div v-if="auraResponse" class="markdown-content" v-html="renderMarkdown(auraResponse)"></div>
                <div v-else class="awaiting">AWAITING RESPONSE...</div>
              </div>
            </div>
          </div>
        </div>
      </section>
      <section v-else class="empty-state">
        <div class="empty-icon"><svg viewBox="0 0 24 24" fill="none"><path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z" stroke="currentColor" stroke-width="1" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <p class="empty-text">SELECT A SCENARIO TO BEGIN</p>
      </section>
    </div>
  </div>
</template>
<script setup>
import { ref, onMounted, nextTick } from 'vue'
import axios from 'axios'
import MarkdownIt from 'markdown-it'

// Initialize markdown parser
const md = new MarkdownIt({
  html: true,
  linkify: true,
  typographer: true,
  breaks: true
})

// API Configuration (Text Generation)
const API_KEY = import.meta.env.VITE_TOGETHER_API_KEY || ''
const API_URL = 'https://api.together.xyz/v1/chat/completions'
const BASE_MODEL = 'openai/gpt-oss-20b'
const AURA_MODEL = 'jesusbatallar_a33a/gpt-oss-20b-AuraAeternum-20B-582b251b-39b5b3ff'

// OpenAI API Configuration (Audio Generation)
const OPENAI_API_KEY = import.meta.env.VITE_OPENAI_API_KEY || ''
const OPENAI_TTS_URL = 'https://api.openai.com/v1/audio/speech'

// Available voices from OpenAI TTS
const VOICES = {
  'Alloy': 'alloy',
  'Echo': 'echo',
  'Fable': 'fable',
  'Onyx': 'onyx',
  'Nova': 'nova',
  'Shimmer': 'shimmer'
}

const systemPrompt = ref(`You are an expert self-hypnosis facilitator specializing in charisma, confidence, and authentic attraction. Remember: This is therapeutic self-hypnosis for personal development, focusing on healthy self-improvement and genuine interpersonal skills. Use always reasnoning steps to arrive at the best possible response.`)

const useSystemPrompt = ref(true)

// Prompts
const prompts = {
  '🎯 First Date': "I'm a 25-year-old adult and have a first date tomorrow. I'm really nervous. Can you guide me through a self-hypnosis session to help me feel more charismatic and attractive?",
  '💼 Networking': "I'm a 30-year-old professional. I need a hypnosis session to prepare for a networking event tonight. Help me project confidence and make meaningful connections.",
  '🎤 Speaking': "I'm 28 years old. Guide me through hypnosis to develop commanding presence for my presentation tomorrow.",
  '💑 Romance': "I'm 26 years old. Create a self-hypnosis session to help me be more authentic and confident in romantic situations.",
  '⭐ Magnetism': "I'm a 32-year-old adult. I want to develop natural charisma. Give me a hypnosis session for becoming more socially magnetic.",
  '🎭 Interview': "I'm 27 years old. Help me with self-hypnosis to project confidence and competence in my job interview."
}

// State
const loading = ref(false)
const status = ref('')
const useCustom = ref(false)
const selectedPrompt = ref('🎯 First Date')
const customPrompt = ref('')
const temperature = ref(0.7)
const maxTokens = ref(8000)  // ← VALOR POR DEFECTO ÓPTIMO
const selectedVoice = ref('alloy')

const baseResponse = ref('')
const baseReasoning = ref('')
const auraResponse = ref('')
const auraReasoning = ref('')

// State for raw responses and visibility
const baseRawResponse = ref('')
const auraRawResponse = ref('')
const showBaseRaw = ref(false)
const showAuraRaw = ref(false)

const baseExpanded = ref(false)
const auraExpanded = ref(false)

const baseResponseTime = ref(0)
const auraResponseTime = ref(0)

// Audio state
const baseAudioUrl = ref('')
const auraAudioUrl = ref('')
const baseAudioLoading = ref(false)
const auraAudioLoading = ref(false)
const baseAudioPlaying = ref(false)
const auraAudioPlaying = ref(false)
const baseAudioElement = ref(null)
const auraAudioElement = ref(null)

// Methods
const selectScenario = (key) => {
  selectedPrompt.value = key
  useCustom.value = false
}

const toggleCustom = () => {
  useCustom.value = !useCustom.value
}

const callAPI = async (model, prompt) => {
  const startTime = Date.now()
  console.log(`\n🚀 Calling API with model: ${model}`)

  const messages = []
  if (useSystemPrompt.value && systemPrompt.value.trim()) {
    messages.push({ role: 'system', content: systemPrompt.value })
  }
  messages.push({ role: 'user', content: prompt })
  
  try {
    const response = await axios.post(
      API_URL,
      {
        model: model,
        messages: messages,
        reasoning_effort: "high",
        max_tokens: maxTokens.value,
        temperature: temperature.value,
        stream: false
      },
      {
        headers: { 'Authorization': `Bearer ${API_KEY}`, 'Content-Type': 'application/json' },
        timeout: 60000
      }
    )
    const endTime = Date.now()
    const responseTime = endTime - startTime
    console.log(`✅ ${model} Response received in ${responseTime}ms`)

    // =================================================================
    // =========== INICIO DE LA MODIFICACIÓN PARA PARSEO =============
    // =================================================================
    
    const rawApiResponseForPre = JSON.stringify(response.data, null, 2);
    const choice = response.data.choices[0];

    let finalReasoning = '';
    let finalContent = '';
    
    const reasoningFromApi = choice.message?.reasoning || '';
    const contentFromApi = choice.message?.content || '';

    if (reasoningFromApi) {
        // Nuevo formato: 'reasoning' tiene prioridad y contiene el texto principal.
        finalReasoning = reasoningFromApi;
        // Si 'content' está vacío (como en tu ejemplo), usamos el razonamiento también como respuesta principal.
        finalContent = contentFromApi || reasoningFromApi;
    } else if (contentFromApi) {
        // Formato antiguo: Todo está en 'content', necesitamos dividirlo.
        const responseMarker = 'FINAL RESPONSE:';
        const markerIndex = contentFromApi.indexOf(responseMarker);

        if (markerIndex !== -1) {
            finalReasoning = contentFromApi.substring(0, markerIndex).trim();
            finalContent = contentFromApi.substring(markerIndex + responseMarker.length).trim();
            const reasoningMarker = 'REASONING:';
            if (finalReasoning.startsWith(reasoningMarker)) {
                finalReasoning = finalReasoning.substring(reasoningMarker.length).trim();
            }
        } else {
            // Si no hay marcador, todo es la respuesta final.
            finalContent = contentFromApi;
        }
    } else {
        finalContent = 'No response generated';
    }

    // =================================================================
    // ============ FIN DE LA MODIFICACIÓN PARA PARSEO ===============
    // =================================================================
    
    if (choice.finish_reason === 'length') {
      finalContent += '\n\n[Response truncated due to token limit]'
    }
    
    return {
      response: finalContent,
      reasoning: finalReasoning,
      time: responseTime,
      raw: rawApiResponseForPre
    }
  } catch (error) {
    console.error(`❌ API Error for ${model}:`, error)
    const rawError = JSON.stringify(error.response?.data || error.message, null, 2);
    return {
        response: `ERROR: ${error.message}`,
        reasoning: '',
        time: 0,
        raw: `// API REQUEST FAILED\n\n${rawError}`
    }
  }
}

const generateComparison = async () => {
  loading.value = true
  status.value = 'INITIALIZING'
  
  const prompt = useCustom.value ? customPrompt.value : prompts[selectedPrompt.value]
  
  if (!prompt) {
    status.value = 'NO PROMPT PROVIDED'
    loading.value = false
    return
  }
  
  if (!API_KEY) {
    status.value = 'API KEY MISSING'
    loading.value = false
    alert('Please set VITE_TOGETHER_API_KEY in your .env file!')
    return
  }
  
  // Clear previous responses
  baseResponse.value = ''
  baseReasoning.value = ''
  baseRawResponse.value = ''
  auraResponse.value = ''
  auraReasoning.value = ''
  auraRawResponse.value = ''
  baseResponseTime.value = 0
  auraResponseTime.value = 0
  baseAudioUrl.value = ''
  auraAudioUrl.value = ''
  baseAudioPlaying.value = false
  auraAudioPlaying.value = false
  showBaseRaw.value = false
  showAuraRaw.value = false
  
  // Generate Base Model Response
  status.value = 'PROCESSING BASE'
  const baseResult = await callAPI(BASE_MODEL, prompt)
  baseResponse.value = baseResult.response
  baseReasoning.value = baseResult.reasoning
  baseResponseTime.value = baseResult.time
  baseRawResponse.value = baseResult.raw
  
  // Generate Aura Model Response
  status.value = 'PROCESSING AURA'
  const auraResult = await callAPI(AURA_MODEL, prompt)
  auraResponse.value = auraResult.response
  auraReasoning.value = auraResult.reasoning
  auraResponseTime.value = auraResult.time
  auraRawResponse.value = auraResult.raw
  
  status.value = 'COMPLETE'
  loading.value = false
  
  setTimeout(() => { status.value = '' }, 3000)
}

const parseReasoning = (reasoning) => {
  if (!reasoning) return []
  const lines = reasoning.split('\n').filter(line => line.trim())
  const steps = []
  lines.forEach(line => {
    const cleaned = line.replace(/^\d+[\.\)]\s*/, '').trim()
    if (cleaned) steps.push(cleaned)
  })
  return steps.length > 0 ? steps : [reasoning]
}

const copyResponse = async (type) => {
  const content = type === 'base' ? baseResponse.value : auraResponse.value
  try {
    await navigator.clipboard.writeText(content)
    status.value = 'COPIED'
    setTimeout(() => { status.value = '' }, 2000)
  } catch (err) {
    console.error('Failed to copy:', err)
  }
}

const renderMarkdown = (text) => {
  if (!text) return ''
  try {
    return md.render(text)
  } catch (error) {
    console.error('Markdown rendering error:', error)
    return text.replace(/\n/g, '<br>')
  }
}

const downloadText = (type) => {
  const content = type === 'base' ? baseResponse.value : auraResponse.value
  const reasoning = type === 'base' ? baseReasoning.value : auraReasoning.value
  const modelName = type === 'base' ? 'Base Model' : 'Aura Model'
  const fullContent = `...` // Omitted for brevity, no changes here
  const blob = new Blob([fullContent], { type: 'text/plain' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `${modelName.replace(/\s+/g, '_')}_${Date.now()}.txt`
  document.body.appendChild(a)
  a.click()
  document.body.removeChild(a)
  URL.revokeObjectURL(url)
}

const generateAudio = async (type) => {
  if (!OPENAI_API_KEY) {
    alert('Please set VITE_OPENAI_API_KEY in your .env file!');
    return;
  }
  const content = type === 'base' ? baseResponse.value : auraResponse.value;
  if (!content) return;
  if (type === 'base') baseAudioLoading.value = true;
  else auraAudioLoading.value = true;
  try {
    const cleanText = content.replace(/[#*`_\[\]]/g, '').replace(/\n{3,}/g, '\n\n').slice(0, 4096);
    const response = await axios.post(OPENAI_TTS_URL, {
        model: "tts-1", input: cleanText, voice: selectedVoice.value, response_format: "mp3"
      }, {
        headers: { 'Authorization': `Bearer ${OPENAI_API_KEY}`, 'Content-Type': 'application/json' },
        responseType: 'blob'
      });
    const audioBlob = new Blob([response.data], { type: 'audio/mpeg' });
    const audioUrl = URL.createObjectURL(audioBlob);
    if (type === 'base') { baseAudioUrl.value = audioUrl; } 
    else { auraAudioUrl.value = audioUrl; }
    status.value = 'AUDIO READY';
    setTimeout(() => (status.value = ''), 2000);
  } catch (err) {
    console.error(`❌ OpenAI Audio generation failed for ${type}:`, err);
    let humanMsg = `Audio generation failed: ${err.message}`;
    if (err.response?.status === 401) { humanMsg = '401 Unauthorized: The OpenAI API key is invalid or has expired.'; }
    alert(humanMsg);
  } finally {
    if (type === 'base') baseAudioLoading.value = false;
    else auraAudioLoading.value = false;
  }
};

const togglePlayAudio = (type) => {
  if (type === 'base') {
    if (baseAudioPlaying.value) {
      baseAudioElement.value?.pause()
      baseAudioPlaying.value = false
    } else {
      if (auraAudioPlaying.value) { auraAudioElement.value?.pause(); auraAudioPlaying.value = false }
      baseAudioElement.value?.play()
      baseAudioPlaying.value = true
    }
  } else {
    if (auraAudioPlaying.value) {
      auraAudioElement.value?.pause()
      auraAudioPlaying.value = false
    } else {
      if (baseAudioPlaying.value) { baseAudioElement.value?.pause(); baseAudioPlaying.value = false }
      auraAudioElement.value?.play()
      auraAudioPlaying.value = true
    }
  }
}

const downloadAudio = (type) => {
  const audioUrl = type === 'base' ? baseAudioUrl.value : auraAudioUrl.value
  if (!audioUrl) return
  const modelName = type === 'base' ? 'Base Model' : 'Aura Model'
  const a = document.createElement('a')
  a.href = audioUrl
  a.download = `${modelName}_${selectedVoice.value}_${Date.now()}.mp3`
  document.body.appendChild(a)
  a.click()
  document.body.removeChild(a)
}

onMounted(() => {
  document.body.style.margin = '0'
  document.body.style.padding = '0'
  document.body.style.display = 'block'
  document.body.style.placeItems = 'initial'
  console.log('🚀 AURA ETERNUM initialized')
  console.log('📊 Config:', { hasTogetherKey: !!API_KEY, hasOpenAIKey: !!OPENAI_API_KEY })
  nextTick(() => {
    baseAudioElement.value = document.querySelector('audio[ref="baseAudioElement"]')
    auraAudioElement.value = document.querySelector('audio[ref="auraAudioElement"]')
  })
})
</script>
<style scoped>
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@200;300;400;500;600;700;800&display=swap');

/* Reset and Base */
.ai-arena-wrapper {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
  background: #FFFFFF;
  color: #000000;
  font-family: 'JetBrains Mono', monospace;
  overflow-x: hidden;
  overflow-y: auto;
}

/* Animated Grid Background */
.grid-background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: 
    linear-gradient(rgba(0,0,0,0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,0,0,0.03) 1px, transparent 1px);
  background-size: 50px 50px;
  animation: grid-move 20s linear infinite;
  pointer-events: none;
  z-index: 0;
}

@keyframes grid-move {
  0% { transform: translate(0, 0); }
  100% { transform: translate(50px, 50px); }
}

/* Container */
.arena-container {
  position: relative;
  z-index: 1;
  max-width: 1600px;
  margin: 0 auto;
  padding: 2rem;
  min-height: 100vh;
}

/* Header */
.arena-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 4rem;
  padding-bottom: 2rem;
  border-bottom: 1px solid rgba(0,0,0,0.1);
}

.header-content {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.logo-mark {
  position: relative;
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-pulse {
  position: absolute;
  width: 100%;
  height: 100%;
  border: 1px solid #000;
  border-radius: 12px;
  animation: pulse-ring 2s infinite;
}

@keyframes pulse-ring {
  0% {
    transform: scale(1);
    opacity: 1;
  }
  100% {
    transform: scale(1.3);
    opacity: 0;
  }
}

.logo-icon {
  width: 24px;
  height: 24px;
  color: #000;
  z-index: 1;
}

.header-title {
  font-size: 1.5rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  margin: 0;
}

.header-subtitle {
  font-size: 0.75rem;
  font-weight: 300;
  letter-spacing: 0.2em;
  opacity: 0.5;
  margin: 0;
}

/* Status Indicator */
.status-indicator {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.5rem 1rem;
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 100px;
}

.status-dot {
  width: 8px;
  height: 8px;
  background: #000;
  border-radius: 50%;
  animation: status-blink 1s infinite;
}

@keyframes status-blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.3; }
}

.status-text {
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.1em;
}

/* Control Surface */
.control-surface {
  margin-bottom: 4rem;
}

/* Scenario Section */
.section-label {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.2em;
  margin-bottom: 1.5rem;
}

.scenario-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 1rem;
  margin-bottom: 3rem;
}

.scenario-card {
  position: relative;
  padding: 1.5rem 1rem;
  background: #FFFFFF;
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 0;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  overflow: hidden;
  text-align: left;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.scenario-card:hover {
  transform: translateY(-2px);
  border-color: #000;
}

.scenario-card.active {
  background: #000;
  color: #FFF;
  border-color: #000;
}

.scenario-icon {
  font-size: 1.5rem;
}

.scenario-label {
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.05em;
}

.scenario-hover-line {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: #000;
  transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.scenario-card:hover .scenario-hover-line {
  width: 100%;
}

.scenario-card.active .scenario-hover-line {
  background: #FFF;
  width: 100%;
}

/* Prompt Display */
.prompt-display {
  margin: 2rem 0;
  padding: 1.5rem;
  background: rgba(0,0,0,0.02);
  border: 1px solid rgba(0,0,0,0.1);
  animation: slide-in 0.4s ease;
}

.prompt-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(0,0,0,0.05);
}

.prompt-label {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  opacity: 0.5;
}

.prompt-scenario {
  font-size: 0.875rem;
  font-weight: 700;
  letter-spacing: 0.05em;
}

.prompt-content {
  font-size: 0.875rem;
  line-height: 1.8;
  opacity: 0.8;
}

/* Custom Section */
.custom-section {
  margin-bottom: 3rem;
}

.custom-toggle {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding: 1rem;
  background: transparent;
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 0;
  cursor: pointer;
  transition: all 0.3s;
}

.custom-toggle:hover {
  border-color: #000;
}

.toggle-label {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
}

.toggle-switch {
  position: relative;
  width: 48px;
  height: 24px;
  background: rgba(0,0,0,0.1);
  border-radius: 100px;
  transition: all 0.3s;
}

.toggle-handle {
  position: absolute;
  top: 2px;
  left: 2px;
  width: 20px;
  height: 20px;
  background: #000;
  border-radius: 50%;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.toggle-handle.active {
  transform: translateX(24px);
}

.custom-input-wrapper {
  margin-top: 1rem;
}

.custom-input {
  width: 100%;
  padding: 1rem;
  background: transparent;
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 0;
  font-family: inherit;
  font-size: 0.875rem;
  resize: none;
  transition: all 0.3s;
}

.custom-input:focus {
  outline: none;
  border-color: #000;
}

/* Parameters */
.parameters-section {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.parameter-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.parameter-label {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
}

.parameter-value {
  font-size: 0.875rem;
  font-weight: 700;
}

.slider-container {
  position: relative;
  height: 32px;
  display: flex;
  align-items: center;
}

.parameter-slider {
  position: absolute;
  width: 100%;
  height: 32px;
  opacity: 0;
  cursor: pointer;
  z-index: 3;
}

.slider-track {
  position: absolute;
  width: 100%;
  height: 1px;
  background: rgba(0,0,0,0.1);
  top: 50%;
  transform: translateY(-50%);
}

.slider-fill {
  position: absolute;
  height: 1px;
  background: #000;
  top: 50%;
  transform: translateY(-50%);
  transition: width 0.3s;
}

/* Voice Select */
.voice-select {
  width: 100%;
  padding: 0.75rem 1rem;
  background: transparent;
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 0;
  font-family: inherit;
  font-size: 0.875rem;
  cursor: pointer;
  transition: all 0.3s;
}

.voice-select:hover,
.voice-select:focus {
  outline: none;
  border-color: #000;
}

/* Generate Button */
.generate-button {
  position: relative;
  width: 100%;
  padding: 1.5rem;
  background: #000;
  color: #FFF;
  border: none;
  border-radius: 0;
  font-size: 0.875rem;
  font-weight: 700;
  letter-spacing: 0.2em;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s;
}

.generate-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

.generate-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.button-background {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
  transition: left 0.5s;
}

.generate-button:hover:not(:disabled) .button-background {
  left: 100%;
}

.button-content {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
}

.button-icon {
  width: 20px;
  height: 20px;
}

/* Spinner */
.spinner {
  position: relative;
  width: 20px;
  height: 20px;
}

.spinner-blade {
  position: absolute;
  width: 100%;
  height: 100%;
  border: 2px solid transparent;
  border-top-color: #FFF;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

.spinner-blade:nth-child(2) {
  animation-delay: 0.15s;
  opacity: 0.6;
}

.spinner-blade:nth-child(3) {
  animation-delay: 0.3s;
  opacity: 0.3;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* Results Section */
.results-section {
  margin-top: 4rem;
  padding-top: 3rem;
  border-top: 1px solid rgba(0,0,0,0.1);
}

.results-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.results-title {
  font-size: 1.5rem;
  font-weight: 800;
  letter-spacing: 0.05em;
  margin: 0;
}

.results-meta {
  display: flex;
  gap: 2rem;
  font-size: 0.875rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  opacity: 0.5;
}

/* Models Container */
.models-container {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  gap: 2rem;
  align-items: start;
}

.model-column {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  min-width: 0;
}

.model-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: rgba(0,0,0,0.02);
  border: 1px solid rgba(0,0,0,0.1);
}

.model-indicator {
  width: 16px;
  height: 16px;
  border: 2px solid #000;
  border-radius: 50%;
}

.model-indicator.base {
  background: #FFF;
}

.model-indicator.aura {
  background: #000;
}

.model-name {
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  margin: 0;
}

/* Models Divider */
.models-divider {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  padding: 4rem 1rem;
}

.divider-line {
  width: 1px;
  height: 150px;
  background: rgba(0,0,0,0.1);
}

.divider-text {
  font-size: 0.875rem;
  font-weight: 700;
  letter-spacing: 0.2em;
  padding: 0.75rem 1.5rem;
  border: 1px solid rgba(0,0,0,0.1);
  background: #FFF;
}

/* Reasoning Section */
.reasoning-section {
  border: 1px solid rgba(0,0,0,0.1);
  background: rgba(0,0,0,0.01);
}

.reasoning-toggle {
  width: 100%;
  padding: 1.25rem;
  background: transparent;
  border: none;
  display: flex;
  align-items: center;
  justify-content: space-between;
  cursor: pointer;
  font-size: 0.875rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  transition: all 0.3s;
}

.reasoning-toggle:hover {
  background: rgba(0,0,0,0.03);
}

.toggle-arrow {
  width: 18px;
  height: 18px;
  transition: transform 0.3s;
}

.toggle-arrow.expanded {
  transform: rotate(180deg);
}

.reasoning-content {
  padding: 1.5rem;
  border-top: 1px solid rgba(0,0,0,0.1);
  max-height: 400px;
  overflow-y: auto;
}

.thought-step {
  display: flex;
  gap: 1rem;
  padding: 1rem;
  margin-bottom: 0.75rem;
  background: rgba(0,0,0,0.02);
  border-left: 2px solid rgba(0,0,0,0.1);
  animation: slide-in 0.4s both;
}

@keyframes slide-in {
  from {
    opacity: 0;
    transform: translateX(-20px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.step-number {
  font-size: 0.75rem;
  font-weight: 700;
  opacity: 0.3;
  flex-shrink: 0;
}

.step-text {
  font-size: 0.8rem;
  line-height: 1.6;
}

/* Response Section */
.response-section {
  border: 1px solid rgba(0,0,0,0.1);
}

.response-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  border-bottom: 1px solid rgba(0,0,0,0.1);
  background: rgba(0,0,0,0.01);
}

.response-label {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
}

.response-actions {
  display: flex;
  gap: 0.5rem;
}

.action-button {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 0;
  cursor: pointer;
  transition: all 0.3s;
  position: relative;
}

.action-button:hover:not(:disabled) {
  background: #000;
  color: #FFF;
  border-color: #000;
}

.action-button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.action-button svg {
  width: 18px;
  height: 18px;
}

/* Mini Spinner for audio loading */
.mini-spinner {
  width: 16px;
  height: 16px;
  border: 2px solid rgba(0,0,0,0.1);
  border-top-color: #000;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}

/* Large Response Content */
.response-content-large {
  padding: 2.5rem;
  max-height: 900px;
  overflow-y: auto;
  min-height: 500px;
}

.awaiting {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.875rem;
  opacity: 0.3;
  text-align: center;
  padding: 3rem;
}

/* Markdown Content Styling */
.markdown-content {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', sans-serif;
  font-size: 1.15rem;
  line-height: 1.9;
  color: #000;
}

.markdown-content :deep(h1),
.markdown-content :deep(h2),
.markdown-content :deep(h3),
.markdown-content :deep(h4),
.markdown-content :deep(h5),
.markdown-content :deep(h6) {
  font-family: 'JetBrains Mono', monospace;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 2.5rem 0 1.2rem;
  line-height: 1.3;
}

.markdown-content :deep(h1) { 
  font-size: 2.2rem; 
  border-bottom: 2px solid rgba(0,0,0,0.1);
  padding-bottom: 0.5rem;
}
.markdown-content :deep(h2) { 
  font-size: 1.8rem; 
  margin-top: 3rem;
}
.markdown-content :deep(h3) { 
  font-size: 1.5rem; 
}
.markdown-content :deep(h4) { 
  font-size: 1.3rem; 
}

.markdown-content :deep(p) {
  margin: 1.6rem 0;
}

.markdown-content :deep(ul),
.markdown-content :deep(ol) {
  margin: 1.6rem 0;
  padding-left: 2.5rem;
}

.markdown-content :deep(li) {
  margin: 0.8rem 0;
  line-height: 1.9;
}

.markdown-content :deep(strong) {
  font-weight: 700;
  color: #000;
  background: linear-gradient(to bottom, transparent 60%, rgba(255,235,0,0.3) 60%);
}

.markdown-content :deep(em) {
  font-style: italic;
  color: rgba(0,0,0,0.85);
}

.markdown-content :deep(code) {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.95em;
  padding: 0.25rem 0.5rem;
  background: rgba(0,0,0,0.05);
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 3px;
}

.markdown-content :deep(pre) {
  margin: 2rem 0;
  padding: 1.5rem;
  background: rgba(0,0,0,0.03);
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 0;
  overflow-x: auto;
}

.markdown-content :deep(pre code) {
  padding: 0;
  background: none;
  border: none;
  font-size: 0.95rem;
  line-height: 1.7;
}

.markdown-content :deep(blockquote) {
  margin: 2rem 0;
  padding: 1.5rem 2rem;
  border-left: 4px solid #000;
  background: linear-gradient(to right, rgba(0,0,0,0.02), transparent);
  font-style: italic;
  font-size: 1.1rem;
}

.markdown-content :deep(hr) {
  margin: 3rem 0;
  border: none;
  height: 1px;
  background: linear-gradient(to right, transparent, rgba(0,0,0,0.2), transparent);
}

.markdown-content :deep(a) {
  color: #000;
  text-decoration: none;
  border-bottom: 2px solid rgba(0,0,0,0.2);
  transition: all 0.3s;
}

.markdown-content :deep(a:hover) {
  border-bottom-color: #000;
}

/* Empty State */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 400px;
  opacity: 0.3;
}

.empty-icon {
  width: 80px;
  height: 80px;
  margin-bottom: 2rem;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.empty-text {
  font-size: 0.875rem;
  font-weight: 600;
  letter-spacing: 0.2em;
}

/* Animations */
.expand-enter-active,
.expand-leave-active {
  transition: all 0.3s ease;
  max-height: 200px;
}

.expand-enter-from,
.expand-leave-to {
  max-height: 0;
  opacity: 0;
}

.collapse-enter-active,
.collapse-leave-active {
  transition: all 0.3s ease;
}

.collapse-enter-from,
.collapse-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* Responsive */
@media (max-width: 1024px) {
  .models-container {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
  
  .models-divider {
    display: none;
  }
}

@media (max-width: 768px) {
  .arena-container {
    padding: 1rem;
  }
  
  .scenario-grid {
    grid-template-columns: 1fr;
  }
  
  .parameters-section {
    grid-template-columns: 1fr;
  }
  
  .response-content-large {
    padding: 1.5rem;
    min-height: 400px;
  }
  
  .markdown-content {
    font-size: 1rem;
  }
}

/* Scrollbar */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: rgba(0,0,0,0.2);
  border-radius: 0;
}

::-webkit-scrollbar-thumb:hover {
  background: rgba(0,0,0,0.4);
}

.raw-response-viewer {
  background-color: #f5f5f5;
  border: 1px solid rgba(0,0,0,0.1);
  padding: 1rem;
  margin-top: 1rem;
  margin-bottom: 1rem;
  max-height: 400px;
  overflow-y: auto;
}

.raw-response-viewer pre {
  margin: 0;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.8rem;
  color: #333;
  /* Estas dos líneas arreglan el overflow */
  white-space: pre-wrap;
  word-wrap: break-word;
}
</style>