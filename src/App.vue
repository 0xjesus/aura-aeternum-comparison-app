<template>
  <div class="ai-arena-wrapper">
    <!-- Animated Background Grid -->
    <div class="grid-background"></div>
    
    <!-- Main Container -->
    <div class="arena-container">
      <!-- Header -->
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
        
        <!-- Live Status -->
        <div v-if="status" class="status-indicator">
          <span class="status-dot"></span>
          <span class="status-text">{{ status }}</span>
        </div>
      </header>

      <!-- Control Surface -->
      <section class="control-surface">
        <!-- Scenario Grid -->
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

        <!-- Selected Prompt Display -->
        <div v-if="!useCustom && selectedPrompt" class="prompt-display">
          <div class="prompt-header">
            <span class="prompt-label">CURRENT PROMPT</span>
            <span class="prompt-scenario">{{ selectedPrompt }}</span>
          </div>
          <div class="prompt-content">
            {{ prompts[selectedPrompt] }}
          </div>
        </div>

        <!-- Custom Mode -->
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

        <!-- Parameters -->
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
                min="400"
                max="2000"
                step="100"
                class="parameter-slider"
              >
              <div class="slider-track"></div>
              <div class="slider-fill" :style="`width: ${((maxTokens - 400) / 1600) * 100}%`"></div>
            </div>
          </div>
        </div>

        <!-- Generate Button -->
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

      <!-- Results Section -->
      <section v-if="baseResponse || auraResponse" class="results-section">
        <div class="results-header">
          <h2 class="results-title">COMPARISON RESULTS</h2>
          <div class="results-meta">
            <span v-if="baseResponseTime">BASE: {{ baseResponseTime }}MS</span>
            <span v-if="auraResponseTime">AURA: {{ auraResponseTime }}MS</span>
          </div>
        </div>

        <div class="models-container">
          <!-- Base Model -->
          <div class="model-column">
            <div class="model-header">
              <div class="model-indicator base"></div>
              <h3 class="model-name">BASE MODEL</h3>
            </div>
            
            <!-- Chain of Thought -->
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
            
            <!-- Response -->
            <div class="response-section">
              <div class="response-header">
                <span class="response-label">RESPONSE</span>
                <div class="response-actions">
                  <button @click="copyResponse('base')" class="action-button" title="COPY">
                    <svg viewBox="0 0 24 24" fill="none">
                      <path d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" stroke="currentColor" stroke-width="1.5"/>
                    </svg>
                  </button>
                </div>
              </div>
              <div class="response-content">
                <div v-if="baseResponse" class="markdown-content" v-html="renderMarkdown(baseResponse)"></div>
                <div v-else class="awaiting">AWAITING RESPONSE...</div>
              </div>
            </div>
          </div>

          <!-- Divider -->
          <div class="models-divider">
            <div class="divider-line"></div>
            <span class="divider-text">VS</span>
            <div class="divider-line"></div>
          </div>

          <!-- Aura Model -->
          <div class="model-column">
            <div class="model-header">
              <div class="model-indicator aura"></div>
              <h3 class="model-name">AURA MODEL</h3>
            </div>
            
            <!-- Chain of Thought -->
            <div v-if="auraReasoning" class="reasoning-section">
              <button @click="auraExpanded = !auraExpanded" class="reasoning-toggle">
                <span>CHAIN OF THOUGHT</span>
                <svg class="toggle-arrow" :class="{ 'expanded': auraExpanded }" viewBox="0 0 24 24" fill="none">
                  <path d="M6 9l6 6 6-6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </button>
              
              <transition name="collapse">
                <div v-if="auraExpanded" class="reasoning-content">
                  <div
                    v-for="(step, index) in parseReasoning(auraReasoning)"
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
            
            <!-- Response -->
            <div class="response-section">
              <div class="response-header">
                <span class="response-label">RESPONSE</span>
                <div class="response-actions">
                  <button @click="copyResponse('aura')" class="action-button" title="COPY">
                    <svg viewBox="0 0 24 24" fill="none">
                      <path d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" stroke="currentColor" stroke-width="1.5"/>
                    </svg>
                  </button>
                </div>
              </div>
              <div class="response-content">
                <div v-if="auraResponse" class="markdown-content" v-html="renderMarkdown(auraResponse)"></div>
                <div v-else class="awaiting">AWAITING RESPONSE...</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Empty State -->
      <section v-else class="empty-state">
        <div class="empty-icon">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z" stroke="currentColor" stroke-width="1" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
        <p class="empty-text">SELECT A SCENARIO TO BEGIN</p>
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import MarkdownIt from 'markdown-it'

// Initialize markdown parser
const md = new MarkdownIt({
  html: true,
  linkify: true,
  typographer: true,
  breaks: true
})

// API Configuration
const API_KEY = import.meta.env.VITE_TOGETHER_API_KEY || ''
const API_URL = 'https://api.together.xyz/v1/chat/completions'
const BASE_MODEL = 'openai/gpt-oss-20b'
const AURA_MODEL = 'jesusbatallar_a33a/gpt-oss-20b-AuraAeternum-20B-582b251b-39b5b3ff'

// System Prompt
const SYSTEM_PROMPT = `You are a self-hypnosis facilitator focused on charisma & attraction.
Create structured hypnosis sessions with:
1) Opening → Relaxation → Induction → Deepening → Core Suggestions → Integration → Emergence
2) Behavioral specificity: breath patterns, posture, gaze, voice modulation, pacing, warm tone
3) Focus on authenticity, confidence, and genuine connection
4) Second person, present tense, vivid imagery
5) Include practical anchoring techniques and post-session integration`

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
const maxTokens = ref(1500)

const baseResponse = ref('')
const baseReasoning = ref('')
const auraResponse = ref('')
const auraReasoning = ref('')

const baseExpanded = ref(false)
const auraExpanded = ref(false)

const baseResponseTime = ref(0)
const auraResponseTime = ref(0)

// Methods
const selectScenario = (key) => {
  selectedPrompt.value = key
  useCustom.value = false
  console.log('📍 Selected scenario:', key)
  console.log('📝 Prompt content:', prompts[key])
}

const toggleCustom = () => {
  useCustom.value = !useCustom.value
  console.log('🔄 Custom mode:', useCustom.value)
}

const callAPI = async (model, prompt) => {
  const startTime = Date.now()
  console.log(`\n🚀 Calling API with model: ${model}`)
  console.log('📊 Parameters:', {
    temperature: temperature.value,
    maxTokens: maxTokens.value,
    promptLength: prompt.length
  })
  
  try {
    const requestBody = {
      model: model,
      messages: [
        { role: 'system', content: SYSTEM_PROMPT },
        { role: 'user', content: prompt }
      ],
      max_tokens: maxTokens.value,
      temperature: temperature.value,
      stream: false
    }
    
    console.log('📤 Sending request...')
    
    const response = await axios.post(
      API_URL,
      requestBody,
      {
        headers: {
          'Authorization': `Bearer ${API_KEY}`,
          'Content-Type': 'application/json'
        },
        timeout: 30000
      }
    )
    
    const endTime = Date.now()
    const responseTime = endTime - startTime
    
    console.log(`✅ ${model} Response received in ${responseTime}ms`)
    console.log('📥 Full response structure:', response.data)
    
    // Get the choice data
    const choice = response.data.choices[0]
    console.log('🎯 Choice data:', choice)
    
    // Check different possible response locations
    let content = ''
    let reasoning = ''
    
    // 1. Check message.content (standard)
    if (choice.message && choice.message.content) {
      content = choice.message.content
      console.log('📄 Found content in message.content, length:', content.length)
    }
    
    // 2. Check message.reasoning (Aura model specific)
    if (choice.message && choice.message.reasoning) {
      console.log('🧠 Found reasoning in message.reasoning, length:', choice.message.reasoning.length)
      // If content is empty, use reasoning as content
      if (!content) {
        content = choice.message.reasoning
        console.log('⚠️ Using reasoning as content since content is empty')
      } else {
        reasoning = choice.message.reasoning
      }
    }
    
    // 3. Check for REASONING/FINAL RESPONSE pattern in content
    if (content.includes('REASONING:') && content.includes('FINAL RESPONSE:')) {
      console.log('✨ Found REASONING/FINAL RESPONSE markers')
      const reasoningStart = content.indexOf('REASONING:') + 10
      const responseStart = content.indexOf('FINAL RESPONSE:')
      
      reasoning = content.substring(reasoningStart, responseStart).trim()
      content = content.substring(responseStart + 15).trim()
      
      console.log('🧠 Extracted reasoning length:', reasoning.length)
      console.log('📝 Extracted final response length:', content.length)
    }
    
    // Check if we got cut off
    if (choice.finish_reason === 'length') {
      console.warn('⚠️ Response was cut off due to token limit')
      content += '\n\n[Response truncated due to token limit]'
    }
    
    return {
      response: content || 'No response generated',
      reasoning: reasoning,
      time: responseTime
    }
  } catch (error) {
    console.error(`❌ API Error for ${model}:`, error)
    console.error('Error details:', {
      message: error.message,
      response: error.response?.data,
      status: error.response?.status
    })
    
    const errorMsg = error.response?.data?.error?.message || error.message
    throw new Error(errorMsg)
  }
}

const generateComparison = async () => {
  loading.value = true
  status.value = 'INITIALIZING'
  
  const prompt = useCustom.value ? customPrompt.value : prompts[selectedPrompt.value]
  
  console.log('\n🎯 Starting comparison generation')
  console.log('📌 Using prompt:', prompt)
  
  if (!prompt) {
    status.value = 'NO PROMPT PROVIDED'
    loading.value = false
    console.error('❌ No prompt provided')
    return
  }
  
  if (!API_KEY) {
    status.value = 'API KEY MISSING'
    loading.value = false
    console.error('❌ API key not configured')
    alert('Please set VITE_TOGETHER_API_KEY in your .env file!')
    return
  }
  
  console.log('🔑 API key configured:', API_KEY.substring(0, 10) + '...')
  
  // Clear previous responses
  baseResponse.value = ''
  baseReasoning.value = ''
  auraResponse.value = ''
  auraReasoning.value = ''
  baseResponseTime.value = 0
  auraResponseTime.value = 0
  
  // Generate Base Model Response
  status.value = 'PROCESSING BASE'
  console.log('\n--- BASE MODEL ---')
  try {
    const baseResult = await callAPI(BASE_MODEL, prompt)
    baseResponse.value = baseResult.response
    baseReasoning.value = baseResult.reasoning
    baseResponseTime.value = baseResult.time
    console.log('✅ Base model complete')
  } catch (error) {
    baseResponse.value = `ERROR: ${error.message}`
    console.error('❌ Base model failed:', error.message)
  }
  
  // Generate Aura Model Response
  status.value = 'PROCESSING AURA'
  console.log('\n--- AURA MODEL ---')
  try {
    const auraResult = await callAPI(AURA_MODEL, prompt)
    auraResponse.value = auraResult.response
    auraReasoning.value = auraResult.reasoning
    auraResponseTime.value = auraResult.time
    console.log('✅ Aura model complete')
  } catch (error) {
    auraResponse.value = `ERROR: ${error.message}`
    console.error('❌ Aura model failed:', error.message)
  }
  
  status.value = 'COMPLETE'
  loading.value = false
  
  console.log('\n📊 Final Results:')
  console.log('Base Response Length:', baseResponse.value.length)
  console.log('Base Reasoning Length:', baseReasoning.value.length)
  console.log('Aura Response Length:', auraResponse.value.length)
  console.log('Aura Reasoning Length:', auraReasoning.value.length)
  
  setTimeout(() => {
    status.value = ''
  }, 3000)
}

const parseReasoning = (reasoning) => {
  if (!reasoning) return []
  
  console.log('🔍 Parsing reasoning, input length:', reasoning.length)
  
  const lines = reasoning.split('\n').filter(line => line.trim())
  const steps = []
  lines.forEach(line => {
    const cleaned = line.replace(/^\d+[\.\)]\s*/, '').trim()
    if (cleaned) steps.push(cleaned)
  })
  
  console.log('📝 Parsed into', steps.length, 'steps')
  return steps.length > 0 ? steps : [reasoning]
}

const copyResponse = async (type) => {
  const content = type === 'base' ? baseResponse.value : auraResponse.value
  try {
    await navigator.clipboard.writeText(content)
    status.value = 'COPIED'
    console.log(`📋 Copied ${type} response to clipboard`)
    setTimeout(() => {
      status.value = ''
    }, 2000)
  } catch (err) {
    console.error('❌ Failed to copy:', err)
  }
}

const renderMarkdown = (text) => {
  if (!text) return ''
  
  try {
    const rendered = md.render(text)
    console.log('✅ Markdown rendered')
    return rendered
  } catch (error) {
    console.error('❌ Markdown rendering error:', error)
    // Fallback: at least convert line breaks
    return text.replace(/\n/g, '<br>')
  }
}

onMounted(() => {
  // Reset any global styles that might interfere
  document.body.style.margin = '0'
  document.body.style.padding = '0'
  document.body.style.display = 'block'
  document.body.style.placeItems = 'initial'
  
  console.log('🎨 Global styles reset')
  console.log('🚀 AURA ETERNUM initialized')
  console.log('📊 Initial state:', {
    selectedPrompt: selectedPrompt.value,
    temperature: temperature.value,
    maxTokens: maxTokens.value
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
  max-width: 1400px;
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
  margin-top: 6rem;
  padding-top: 4rem;
  border-top: 1px solid rgba(0,0,0,0.1);
}

.results-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 3rem;
}

.results-title {
  font-size: 1.25rem;
  font-weight: 800;
  letter-spacing: 0.05em;
  margin: 0;
}

.results-meta {
  display: flex;
  gap: 2rem;
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  opacity: 0.5;
}

/* Models Container */
.models-container {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  gap: 3rem;
  align-items: start;
}

.model-column {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.model-header {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.model-indicator {
  width: 12px;
  height: 12px;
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
  font-size: 0.875rem;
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
  padding: 2rem 0;
}

.divider-line {
  width: 1px;
  height: 100px;
  background: rgba(0,0,0,0.1);
}

.divider-text {
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  padding: 0.5rem 1rem;
  border: 1px solid rgba(0,0,0,0.1);
}

/* Reasoning Section */
.reasoning-section {
  border: 1px solid rgba(0,0,0,0.1);
}

.reasoning-toggle {
  width: 100%;
  padding: 1rem;
  background: transparent;
  border: none;
  display: flex;
  align-items: center;
  justify-content: space-between;
  cursor: pointer;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  transition: all 0.3s;
}

.reasoning-toggle:hover {
  background: rgba(0,0,0,0.02);
}

.toggle-arrow {
  width: 16px;
  height: 16px;
  transition: transform 0.3s;
}

.toggle-arrow.expanded {
  transform: rotate(180deg);
}

.reasoning-content {
  padding: 1rem;
  border-top: 1px solid rgba(0,0,0,0.1);
  max-height: 300px;
  overflow-y: auto;
}

.thought-step {
  display: flex;
  gap: 1rem;
  padding: 0.75rem;
  margin-bottom: 0.5rem;
  background: rgba(0,0,0,0.02);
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
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 0;
  cursor: pointer;
  transition: all 0.3s;
}

.action-button:hover {
  background: #000;
  color: #FFF;
  border-color: #000;
}

.action-button svg {
  width: 16px;
  height: 16px;
}

.response-content {
  padding: 1.5rem;
  max-height: 600px;
  overflow-y: auto;
}

.awaiting {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.875rem;
  opacity: 0.3;
  text-align: center;
  padding: 2rem;
}

/* Markdown Content Styling */
.markdown-content {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', sans-serif;
  font-size: 0.95rem;
  line-height: 1.7;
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
  margin: 2rem 0 1rem;
  line-height: 1.3;
}

.markdown-content :deep(h1) { 
  font-size: 1.8rem; 
  border-bottom: 2px solid rgba(0,0,0,0.1);
  padding-bottom: 0.5rem;
}
.markdown-content :deep(h2) { 
  font-size: 1.5rem; 
  margin-top: 2.5rem;
}
.markdown-content :deep(h3) { 
  font-size: 1.25rem; 
}
.markdown-content :deep(h4) { 
  font-size: 1.1rem; 
}

.markdown-content :deep(p) {
  margin: 1.2rem 0;
}

.markdown-content :deep(ul),
.markdown-content :deep(ol) {
  margin: 1.2rem 0;
  padding-left: 2rem;
}

.markdown-content :deep(li) {
  margin: 0.5rem 0;
  line-height: 1.8;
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
  font-size: 0.9em;
  padding: 0.2rem 0.4rem;
  background: rgba(0,0,0,0.05);
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 3px;
}

.markdown-content :deep(pre) {
  margin: 1.5rem 0;
  padding: 1rem;
  background: rgba(0,0,0,0.03);
  border: 1px solid rgba(0,0,0,0.1);
  border-radius: 0;
  overflow-x: auto;
}

.markdown-content :deep(pre code) {
  padding: 0;
  background: none;
  border: none;
  font-size: 0.9rem;
  line-height: 1.6;
}

.markdown-content :deep(blockquote) {
  margin: 1.5rem 0;
  padding: 1rem 1.5rem;
  border-left: 4px solid #000;
  background: linear-gradient(to right, rgba(0,0,0,0.02), transparent);
  font-style: italic;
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
@media (max-width: 768px) {
  .arena-container {
    padding: 1rem;
  }
  
  .models-container {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  
  .models-divider {
    display: none;
  }
  
  .scenario-grid {
    grid-template-columns: 1fr;
  }
  
  .parameters-section {
    grid-template-columns: 1fr;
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
</style>